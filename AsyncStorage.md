# AsyncStorage: fazendo o app lembrar depois de fechado

React Native com TypeScript — Expo SDK 58

Até agora, as informações armazenadas com `useState` são perdidas quando o aplicativo é completamente fechado. Hoje vamos guardar informações no próprio dispositivo para recuperá-las quando o aplicativo for aberto novamente.

## 1. O que é o AsyncStorage?

AsyncStorage é uma biblioteca de armazenamento local que funciona com chaves e valores, como um dicionário.

| Chave | Valor |
| --- | --- |
| `nome` | `Maria` |
| `tema` | `escuro` |
| `favoritos` | `["Pikachu", "Charmander"]` |

O AsyncStorage armazena apenas strings. Os dados permanecem mesmo após fechar o aplicativo ou reiniciar o dispositivo, mas podem ser perdidos ao desinstalar o aplicativo ou limpar seus dados.

**Atenção:** o AsyncStorage não possui criptografia. Para informações sensíveis, como tokens de autenticação, utilize uma solução apropriada, como `expo-secure-store`.

## 2. Instalando

Crie um projeto TypeScript utilizando o Expo SDK 58. Se já possui um projeto nessa versão, não precisa criar outro.

```bash
npx create-expo-app@latest aula-asyncstorage --template blank-typescript@58
cd aula-asyncstorage
```

Instale o AsyncStorage:

```bash
npx expo install @react-native-async-storage/async-storage
```

Para o exemplo da foto, instale também:

```bash
npx expo install expo-image-picker expo-file-system
```

Verifique as dependências e inicie o projeto:

```bash
npx expo install --check
npx expo start
```

O `npx expo install` seleciona versões compatíveis com o SDK do projeto.

Importação:

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage'
```

## 3. Salvando e recuperando um texto simples

`setItem` salva um valor associado a uma chave. `getItem` recupera o valor. Ambas retornam Promises, por isso utilizaremos `async` e `await`.

```tsx
try {
  // Salva o nome utilizando a chave 'nome'.
  await AsyncStorage.setItem('nome', 'Maria')

  // Recupera o valor associado à mesma chave.
  const nome = await AsyncStorage.getItem('nome')
  console.log(nome)
} catch (erro) {
  console.error('Erro ao acessar o armazenamento:', erro)
}
```

Se a chave não existir, `getItem` retorna `null`.

### Tratando erros com try/catch

As operações de armazenamento podem falhar. Por isso, colocamos as operações dentro de `try` e tratamos possíveis erros no `catch`.

- `try`: executa o código que pode falhar.
- `catch`: executa caso ocorra um erro, permitindo informar o usuário e registrar o problema.

Um valor `null` retornado por `getItem` não é um erro: significa apenas que a chave não existe.

### components/CampoNome.tsx

```tsx
import { useState, useEffect } from 'react'
import { View, Text, TextInput, TouchableOpacity, StyleSheet, Alert } from 'react-native'
import AsyncStorage from '@react-native-async-storage/async-storage'

const CampoNome = () => {
  const [nome, setNome] = useState<string>('')

  // Bloqueia alterações durante o carregamento e as operações de escrita.
  const [ocupado, setOcupado] = useState(true)

  // Executa a leitura inicial quando o componente é montado.
  useEffect(() => {
    const carregar = async () => {
      try {
        // Recupera o nome salvo quando o componente é montado.
        const salvo = await AsyncStorage.getItem('nome')
        if (salvo !== null) setNome(salvo)
      } catch (erro) {
        console.error('Não foi possível carregar os dados.', erro)
        Alert.alert('Erro', 'Não foi possível carregar os dados.')
      } finally {
        setOcupado(false)
      }
    }
    carregar()
  }, [])

  const salvar = async () => {
    if (ocupado) return
    setOcupado(true)

    try {
      // Persiste o valor atual do campo de texto.
      await AsyncStorage.setItem('nome', nome)
      Alert.alert('Nome salvo!')
    } catch (erro) {
      console.error('Não foi possível salvar o nome.', erro)
      Alert.alert('Erro', 'Não foi possível salvar o nome.')
    } finally {
      setOcupado(false)
    }
  }

  return (
    <View style={styles.container}>
      <Text>Digite seu nome:</Text>
      <TextInput editable={!ocupado} style={styles.input} value={nome}
        onChangeText={setNome} placeholder="Seu nome" />
      <TouchableOpacity disabled={ocupado} style={styles.botao} onPress={salvar}>
        <Text style={styles.botaoTexto}>Salvar</Text>
      </TouchableOpacity>
    </View>
  )
}

export default CampoNome

const styles = StyleSheet.create({
  container: { gap: 10 },
  input: { borderWidth: 1, borderColor: '#ccc', borderRadius: 8, padding: 10 },
  botao: { backgroundColor: '#4ade9e', padding: 12, borderRadius: 10, alignItems: 'center' },
  botaoTexto: { fontWeight: 'bold' },
})
```

O `useEffect` com `[]` recupera o nome quando o componente é montado. A função `salvar` é executada ao pressionar o botão.

**Teste:** digite um nome, salve, feche completamente o aplicativo e abra novamente. O nome deve reaparecer.

## 4. Salvando a foto escolhida

O AsyncStorage não armazena arquivos de imagem diretamente. Podemos guardar o nome ou endereço (`uri`) do arquivo.

O ImagePicker pode retornar uma imagem localizada no cache, que é temporário. Para evitar perder a foto, vamos copiá-la para `Paths.document`, uma pasta persistente do aplicativo, utilizando a API moderna do `expo-file-system`.

### components/FotoPerfil.tsx

```tsx
import { useState, useEffect } from 'react'
import { View, Image, TouchableOpacity, Text, StyleSheet, Alert } from 'react-native'
import * as ImagePicker from 'expo-image-picker'
import AsyncStorage from '@react-native-async-storage/async-storage'
// File representa um arquivo; Paths fornece os diretórios do aplicativo.
import { File, Paths } from 'expo-file-system'

const CHAVE_FOTO = '@app:foto_perfil'

const FotoPerfil = () => {
  const [foto, setFoto] = useState<string | null>(null)

  // Bloqueia alterações durante o carregamento e as operações de escrita.
  const [ocupado, setOcupado] = useState(true)

  // Executa a leitura inicial quando o componente é montado.
  useEffect(() => {
    const carregar = async () => {
      try {
        // Recupera o nome do arquivo, não a imagem em si.
        const nomeArquivo = await AsyncStorage.getItem(CHAVE_FOTO)
        if (nomeArquivo) {
          // Paths.document é a pasta persistente e privada do aplicativo.
          // Seus arquivos permanecem após fechar o app ou reiniciar o celular,
          // mas normalmente são apagados ao desinstalar o app ou limpar seus dados.
          // Paths.cache guarda arquivos temporários, que o sistema pode apagar.
          // Paths.bundle aponta para os arquivos que acompanham o aplicativo.
          // Nem todo arquivo do celular fica em Paths.document.
          // new File(pasta, nome) cria apenas uma referência ao caminho:
          // não cria um arquivo físico nem carrega seu conteúdo.
          const arquivo = new File(Paths.document, nomeArquivo)
          // exists retorna true se o arquivo existe e está acessível.
          // uri é o endereço completo do arquivo, usado pelo componente Image.
          // Exemplo: file:///.../files/perfil.jpg
          if (arquivo.exists) setFoto(arquivo.uri)
        }
      } catch (erro) {
        console.error('Não foi possível carregar os dados.', erro)
        Alert.alert('Erro', 'Não foi possível carregar os dados.')
      } finally {
        setOcupado(false)
      }
    }
    carregar()
  }, [])

  const escolherFoto = async () => {
    if (ocupado) return
    setOcupado(true)

    try {
      // Abre a galeria para o usuário escolher uma imagem.
      const resultado = await ImagePicker.launchImageLibraryAsync({
        mediaTypes: ['images'],
        quality: 0.8,
      })

      // Continua somente se o usuário não cancelou a seleção.
      if (!resultado.canceled) {
        // O ImagePicker pode fornecer uma URI de uma imagem no cache.
        // Como o cache pode ser limpo pelo sistema, não basta salvar essa URI.
        // Criamos uma referência ao arquivo original usando sua URI completa.
        const origem = new File(resultado.assets[0].uri)
        // Define o caminho da cópia na pasta persistente do aplicativo.
        // Date.now() gera um número baseado no horário atual para evitar
        // repetir nomes. extension preserva a extensão original (ex.: .jpg).
        // Neste momento, o arquivo de destino ainda não foi criado.
        const destino = new File(
          Paths.document,
          `perfil_${Date.now()}${origem.extension}`
        )

        // copy cria uma cópia física da imagem no destino persistente.
        // A imagem original não é movida nem apagada por essa operação.
        await origem.copy(destino)

        // name retorna somente o nome do arquivo (ex.: perfil_123.jpg).
        // O AsyncStorage guarda esse texto, não os pixels da imagem.
        // Ao abrir o app novamente, reconstruímos o caminho com Paths.document.
        await AsyncStorage.setItem(CHAVE_FOTO, destino.name)

        // Atualiza a tela após salvar a nova referência.
        setFoto(destino.uri)

        // Apaga a foto anterior para não acumular arquivos.
        if (foto) {
          // Quando já temos a URI completa, não precisamos informar Paths.document.
          const anterior = new File(foto)
          if (anterior.exists) await anterior.delete()
        }

      }
    } catch (erro) {
      console.error('Não foi possível salvar a foto.', erro)
      Alert.alert('Erro', 'Não foi possível salvar a foto.')
    } finally {
      setOcupado(false)
    }
  }

  const removerFoto = async () => {
    if (ocupado) return
    setOcupado(true)

    try {
      // Remove a referência salva e limpa o estado.
      await AsyncStorage.removeItem(CHAVE_FOTO)
      setFoto(null)

      // Remove também o arquivo físico, caso exista.
      if (foto) {
        const arquivo = new File(foto)
        if (arquivo.exists) await arquivo.delete()
      }
    } catch (erro) {
      console.error('Não foi possível remover a foto.', erro)
      Alert.alert('Erro', 'Não foi possível remover a foto.')
    } finally {
      setOcupado(false)
    }
  }

  return (
    <View style={styles.container}>
      {foto ? (
        <Image source={{ uri: foto }} style={styles.foto} />
      ) : (
        <View style={styles.placeholder} />
      )}
      <TouchableOpacity disabled={ocupado} style={styles.botao} onPress={escolherFoto}>
        <Text>Trocar foto</Text>
      </TouchableOpacity>
      <TouchableOpacity disabled={ocupado} style={styles.remover} onPress={removerFoto}>
        <Text>Remover foto</Text>
      </TouchableOpacity>
    </View>
  )
}

export default FotoPerfil

const styles = StyleSheet.create({
  container: { alignItems: 'center', gap: 14 },
  foto: { width: 120, height: 120, borderRadius: 60 },
  placeholder: { width: 120, height: 120, borderRadius: 60, backgroundColor: '#eee' },
  botao: { backgroundColor: '#4ade9e', padding: 12, borderRadius: 10 },
  remover: { backgroundColor: '#fca5a5', padding: 12, borderRadius: 10 },
})
```

O FileSystem guarda a imagem; o AsyncStorage guarda o nome do arquivo. Ao montar o componente novamente, recuperamos esse nome e reconstruímos a URI.

**Teste:** escolha uma foto, feche o aplicativo e abra novamente. Depois remova a foto e repita o teste.

## 5. Salvando objetos e listas (JSON)

Para salvar objetos, arrays, números e booleanos, podemos utilizar `JSON.stringify` para transformar o valor em texto e `JSON.parse` para recuperá-lo.

```tsx
try {
  const usuario = { nome: 'Maria', idade: 25, tema: 'escuro' }

  // Converte o objeto em texto antes de salvar.
  await AsyncStorage.setItem('usuario', JSON.stringify(usuario))

  // Recupera o texto e converte novamente em objeto.
  const salvo = await AsyncStorage.getItem('usuario')
  if (salvo !== null) {
    const usuario = JSON.parse(salvo)
    console.log(usuario.nome)
  }
} catch (erro) {
  console.error('Erro ao salvar ou recuperar o usuário:', erro)
}
```

### components/ListaFavoritos.tsx

```tsx
import { useState, useEffect } from 'react'
import { View, Text, TextInput, TouchableOpacity, StyleSheet, Alert } from 'react-native'
import AsyncStorage from '@react-native-async-storage/async-storage'

const CHAVE_FAVORITOS = '@app:favoritos'

const ListaFavoritos = () => {
  const [favoritos, setFavoritos] = useState<string[]>([])
  const [produto, setProduto] = useState<string>('')

  // Bloqueia alterações durante o carregamento e as operações de escrita.
  const [ocupado, setOcupado] = useState(true)

  // Executa a leitura inicial quando o componente é montado.
  useEffect(() => {
    const carregar = async () => {
      try {
        // Recupera o JSON salvo anteriormente.
        const salvos = await AsyncStorage.getItem(CHAVE_FAVORITOS)
        // Converte o texto JSON novamente em uma lista.
        if (salvos !== null) setFavoritos(JSON.parse(salvos))
      } catch (erro) {
        console.error('Não foi possível carregar os dados.', erro)
        Alert.alert('Erro', 'Não foi possível carregar os dados.')
      } finally {
        setOcupado(false)
      }
    }
    carregar()
  }, [])

  const adicionarFavorito = async () => {
    if (ocupado) return
    setOcupado(true)

    try {
      // Remove espaços extras e evita valores vazios ou repetidos.
      const nome = produto.trim()
      if (!nome || favoritos.includes(nome)) return

      // Cria uma nova lista sem modificar a anterior.
      const atualizados = [...favoritos, nome]
      // Converte a lista em texto e salva antes de atualizar a tela.
      await AsyncStorage.setItem(CHAVE_FAVORITOS, JSON.stringify(atualizados))
      setFavoritos(atualizados)
      setProduto('')
    } catch (erro) {
      console.error('Não foi possível adicionar o favorito.', erro)
      Alert.alert('Erro', 'Não foi possível adicionar o favorito.')
    } finally {
      setOcupado(false)
    }
  }

  const removerFavorito = async (nome: string) => {
    if (ocupado) return
    setOcupado(true)

    try {
      // Cria uma lista sem o favorito selecionado.
      const atualizados = favoritos.filter(item => item !== nome)
      // Converte a lista em texto e salva antes de atualizar a tela.
      await AsyncStorage.setItem(CHAVE_FAVORITOS, JSON.stringify(atualizados))
      setFavoritos(atualizados)
    } catch (erro) {
      console.error('Não foi possível remover o favorito.', erro)
      Alert.alert('Erro', 'Não foi possível remover o favorito.')
    } finally {
      setOcupado(false)
    }
  }

  return (
    <View style={styles.container}>
      <TextInput editable={!ocupado} style={styles.input} value={produto}
        onChangeText={setProduto} placeholder="Novo favorito" />
      <TouchableOpacity disabled={ocupado} style={styles.botao} onPress={adicionarFavorito}>
        <Text>Adicionar favorito</Text>
      </TouchableOpacity>
      {favoritos.map(item => (
        <View key={item} style={styles.item}>
          <Text>{item}</Text>
          <TouchableOpacity disabled={ocupado} onPress={() => removerFavorito(item)}>
            <Text style={styles.remover}>Remover</Text>
          </TouchableOpacity>
        </View>
      ))}
    </View>
  )
}

export default ListaFavoritos

const styles = StyleSheet.create({
  container: { gap: 10 },
  input: { borderWidth: 1, borderColor: '#ccc', borderRadius: 8, padding: 10 },
  botao: { backgroundColor: '#4ade9e', padding: 12, borderRadius: 10, alignItems: 'center' },
  item: { flexDirection: 'row', justifyContent: 'space-between', padding: 10, backgroundColor: '#eee', borderRadius: 8 },
  remover: { color: '#b91c1c' },
})
```

Ao adicionar ou remover um favorito, criamos uma lista atualizada, convertemos para JSON e salvamos. Ao reabrir, recuperamos a lista com `JSON.parse`.

**Teste:** adicione três favoritos, feche e reabra o aplicativo. Remova um deles e verifique se a remoção também permanece.

## 6. Removendo dados

Para remover somente uma chave:

```tsx
try {
  // Remove somente o valor associado à chave nome.
  await AsyncStorage.removeItem('nome')
} catch (erro) {
  console.error('Erro ao remover os dados:', erro)
}
```

Para apagar todos os dados do AsyncStorage do aplicativo:

```tsx
try {
  // Remove todas as chaves do AsyncStorage.
  await AsyncStorage.clear()
} catch (erro) {
  console.error('Erro ao remover os dados:', erro)
}
```

**Atenção:** `clear()` pode apagar dados de outras funcionalidades que utilizam AsyncStorage. Prefira `removeItem` para remover informações específicas. Apagar uma chave também não apaga arquivos guardados no FileSystem.

Remover um valor do AsyncStorage não altera automaticamente o `useState`. É necessário atualizar o estado também.

## 7. Utilizando os componentes no App.tsx

```tsx
import { ScrollView, Text, StyleSheet } from 'react-native'
import CampoNome from './components/CampoNome'
import FotoPerfil from './components/FotoPerfil'
import ListaFavoritos from './components/ListaFavoritos'

export default function App() {
  // Reúne os três componentes em uma tela com rolagem.
  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.titulo}>Meu perfil</Text>
      <FotoPerfil />
      <CampoNome />
      <Text style={styles.titulo}>Meus favoritos</Text>
      <ListaFavoritos />
    </ScrollView>
  )
}

const styles = StyleSheet.create({
  container: { padding: 24, paddingTop: 60, gap: 24 },
  titulo: { fontSize: 22, fontWeight: 'bold' },
})
```

## 8. Referência rápida

| Função | Retorno | Finalidade |
| --- | --- | --- |
| `setItem(chave, valor)` | `Promise<void>` | Salva uma string |
| `getItem(chave)` | `Promise<string \| null>` | Recupera uma string |
| `removeItem(chave)` | `Promise<void>` | Remove uma chave |
| `clear()` | `Promise<void>` | Remove todos os dados do AsyncStorage |
| `getAllKeys()` | `Promise<string[]>` | Lista as chaves existentes |
| `JSON.stringify(valor)` | `string` para valores JSON válidos | Converte um valor em texto JSON |
| `JSON.parse(texto)` | `any` | Converte texto JSON em valor JavaScript |

## 9. Atividade prática

Crie um aplicativo de perfil que permita salvar o nome, a foto, uma preferência de tema e uma lista de favoritos. Todas as informações devem permanecer após fechar e reabrir o aplicativo. Inclua uma opção para remover cada informação individualmente.

## Documentação

- [AsyncStorage no Expo SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/async-storage/)
- [Expo ImagePicker](https://docs.expo.dev/versions/v58.0.0/sdk/imagepicker/)
- [Expo FileSystem](https://docs.expo.dev/versions/v58.0.0/sdk/filesystem/)

Os exemplos utilizam `try/catch` para tratar erros e `finally` para liberar os controles após cada operação, independentemente de sucesso ou falha. O estado `ocupado` impede alterações durante o carregamento inicial e as operações de escrita. Os exemplos não foram executados em um dispositivo.
