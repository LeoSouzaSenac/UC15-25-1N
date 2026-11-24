# Câmera e galeria: colocando fotos de verdade no app

**React Native + TypeScript | Expo SDK 58**

Nesta aula, vamos aprender a acessar a galeria de fotos, abrir a câmera nativa do celular e construir uma tela de câmera personalizada dentro do aplicativo.

## 1. O que dá pra fazer

- **Abrir a galeria:** escolher uma imagem existente no aparelho.
- **Abrir a câmera do sistema:** tirar uma foto usando a interface nativa do celular.
- **Construir uma câmera personalizada:** mostrar a câmera ao vivo dentro do aplicativo, com botões próprios.

Os dois primeiros caminhos utilizam `expo-image-picker`. O terceiro utiliza `expo-camera`.

## 2. Criando o projeto e instalando

```bash
npx create-expo-app@latest CameraApp --template blank-typescript@sdk-58
cd CameraApp
npx expo install expo-image-picker
npx expo start
```

O `expo install` seleciona a versão da biblioteca compatível com o SDK instalado.

Crie uma pasta `components` na raiz do projeto.

## 3. Permissões

Para escolher imagens, o seletor nativo geralmente não exige uma solicitação explícita de acesso à galeria. Para utilizar a câmera nativa no celular, solicite a permissão antes da captura.

```tsx
import * as ImagePicker from 'expo-image-picker'
import { Alert } from 'react-native'
```

Dentro de uma função assíncrona:

```tsx
const { status } = await ImagePicker.requestCameraPermissionsAsync()

if (status !== 'granted') {
  Alert.alert('Precisamos da câmera pra continuar')
  return
}
```

**Dica:** `ImagePicker.useCameraPermissions()` é um hook que fornece o estado da permissão e uma função para solicitá-la.

## 4. Abrindo a galeria

Crie `components/EscolherFoto.tsx`:

```tsx
import { useState } from 'react'
import { View, Image, TouchableOpacity, Text, StyleSheet } from 'react-native'
import * as ImagePicker from 'expo-image-picker'

const EscolherFoto = () => {
  const [foto, setFoto] = useState<string | null>(null)

  const escolherDaGaleria = async () => {
    const resultado = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ['images'],
      allowsEditing: true,
      aspect: [1, 1],
      quality: 0.8,
    })

    if (!resultado.canceled) {
      setFoto(resultado.assets[0].uri)
    }
  }

  return (
    <View style={styles.container}>
      <TouchableOpacity style={styles.botao} onPress={escolherDaGaleria}>
        <Text style={styles.botaoTexto}>Escolher da galeria</Text>
      </TouchableOpacity>

      {foto && <Image source={{ uri: foto }} style={styles.preview} />}
    </View>
  )
}

export default EscolherFoto

const styles = StyleSheet.create({
  container: { alignItems: 'center', gap: 14 },
  botao: { backgroundColor: '#4ade9e', padding: 12, borderRadius: 10 },
  botaoTexto: { fontWeight: 'bold' },
  preview: { width: 200, height: 200, borderRadius: 12 },
})
```

A propriedade `uri` contém o endereço da imagem selecionada. Como esse endereço é dinâmico, utilizamos `source={{ uri: foto }}` em vez de `require()`.

**Atenção:** `aspect` controla a proporção do recorte no Android. No iOS, o recorte é quadrado.

### Como chamar no App.tsx

```tsx
import { View, StyleSheet } from 'react-native'
import EscolherFoto from './components/EscolherFoto'

export default function App() {
  return (
    <View style={styles.container}>
      <EscolherFoto />
    </View>
  )
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 20 },
})
```

## 5. Abrindo a câmera do sistema

No mesmo componente, acrescente `Alert` ao import de `react-native` e adicione a função abaixo, antes do `return`:

```tsx
const tirarFoto = async () => {
  const { status } = await ImagePicker.requestCameraPermissionsAsync()

  if (status !== 'granted') {
    Alert.alert('Precisamos da câmera pra continuar')
    return
  }

  const resultado = await ImagePicker.launchCameraAsync({
    mediaTypes: ['images'],
    allowsEditing: true,
    quality: 0.8,
  })

  if (!resultado.canceled) {
    setFoto(resultado.assets[0].uri)
  }
}
```

Adicione um segundo botão dentro da `View`, antes do preview:

```tsx
<TouchableOpacity style={styles.botao} onPress={tirarFoto}>
  <Text style={styles.botaoTexto}>Tirar foto</Text>
</TouchableOpacity>
```

Agora o mesmo componente permite escolher uma foto ou tirar uma nova.

**Atenção:** prefira testar em um celular físico pelo Expo Go. Emuladores Android podem oferecer câmera simulada ou webcam. Na web, o comportamento depende do navegador, do dispositivo e das permissões; o seletor deve ser aberto por uma interação do usuário.

## 6. Selecionando várias imagens de uma vez

Crie `components/MultiplasFotos.tsx`:

```tsx
import { useState } from 'react'
import { View, Image, TouchableOpacity, Text, StyleSheet } from 'react-native'
import * as ImagePicker from 'expo-image-picker'

const MultiplasFotos = () => {
  const [fotos, setFotos] = useState<string[]>([])

  const escolherFotos = async () => {
    const resultado = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ['images'],
      allowsMultipleSelection: true,
      selectionLimit: 5,
      quality: 0.8,
    })

    if (!resultado.canceled) {
      const uris = resultado.assets.map(item => item.uri)
      setFotos(uris)
    }
  }

  return (
    <View style={styles.container}>
      <TouchableOpacity style={styles.botao} onPress={escolherFotos}>
        <Text>Escolher fotos</Text>
      </TouchableOpacity>
      <Text>{fotos.length} foto(s) selecionada(s)</Text>
      <View style={styles.galeria}>
        {fotos.map((uri, index) => (
          <Image key={index} source={{ uri }} style={styles.foto} />
        ))}
      </View>
    </View>
  )
}

export default MultiplasFotos

const styles = StyleSheet.create({
  container: { alignItems: 'center', gap: 14 },
  botao: { backgroundColor: '#4ade9e', padding: 12, borderRadius: 10 },
  galeria: { flexDirection: 'row', flexWrap: 'wrap', gap: 10, justifyContent: 'center' },
  foto: { width: 100, height: 100, borderRadius: 8 },
})
```

Para testar, importe `MultiplasFotos` no `App.tsx` e substitua `<EscolherFoto />` por `<MultiplasFotos />`.

**Dica:** `allowsEditing` não funciona junto com `allowsMultipleSelection`. O limite de seleção depende do suporte da plataforma.

## 7. Referência rápida das opções

| Propriedade | Tipo | Para que serve |
| --- | --- | --- |
| `mediaTypes` | `MediaType[]` | `['images']`, `['videos']` ou ambos |
| `allowsEditing` | `boolean` | Permite editar/recortar uma imagem |
| `aspect` | `[number, number]` | Proporção do recorte no Android |
| `quality` | `number` (0–1) | Qualidade de compressão |
| `allowsMultipleSelection` | `boolean` | Seleção múltipla na galeria |
| `selectionLimit` | `number` | Limite de seleção em plataformas compatíveis |
| `base64` | `boolean` | Inclui a representação base64 da imagem |

### Formato do resultado

Quando o usuário seleciona uma imagem (exemplo ilustrativo):

```tsx
{
  canceled: false,
  assets: [
    {
      uri: 'file:///.../foto.jpg',
      width: 1080,
      height: 1920,
      fileName: 'foto.jpg',
      fileSize: 245000
    }
  ]
}
```

Quando cancela:

```tsx
{
  canceled: true,
  assets: null
}
```

`fileName` e `fileSize` são opcionais. Sempre verifique `!resultado.canceled` antes de acessar `assets`.

## 8. Bônus: câmera personalizada com expo-camera

Quando a câmera do sistema não é suficiente, podemos construir nossa própria interface de captura.

```bash
npx expo install expo-camera
```

Crie `components/CameraCustom.tsx`:

```tsx
import { useRef, useState } from 'react'
import { View, TouchableOpacity, Text, Image, StyleSheet, Alert } from 'react-native'
import { CameraView, useCameraPermissions } from 'expo-camera'
import type { CameraType } from 'expo-camera'

const CameraCustom = () => {
  const [permissao, pedirPermissao] = useCameraPermissions()
  const [cameraPronta, setCameraPronta] = useState(false)
  const [capturando, setCapturando] = useState(false)
  const [foto, setFoto] = useState<string | null>(null)
  const [lado, setLado] = useState<CameraType>('back')
  const cameraRef = useRef<CameraView>(null)

  const tirarFoto = async () => {
    if (!cameraPronta || capturando) return

    try {
      setCapturando(true)
      const resultado = await cameraRef.current?.takePictureAsync()
      if (resultado) setFoto(resultado.uri)
    } catch {
      Alert.alert('Erro', 'Não foi possível capturar a foto.')
    } finally {
      setCapturando(false)
    }
  }

  const trocarCamera = () => {
    setCameraPronta(false)
    setLado(lado === 'back' ? 'front' : 'back')
  }

  const tirarOutraFoto = () => {
    setCameraPronta(false)
    setFoto(null)
  }

  if (!permissao) {
    return <Text>Carregando permissões...</Text>
  }

  if (!permissao.granted) {
    return (
      <TouchableOpacity style={styles.botao} onPress={pedirPermissao}>
        <Text>Permitir câmera</Text>
      </TouchableOpacity>
    )
  }

  return (
    <View style={styles.container}>
      {foto ? (
        <>
          <Image source={{ uri: foto }} style={styles.camera} />
          <TouchableOpacity style={styles.botao} onPress={tirarOutraFoto}>
            <Text>Tirar outra foto</Text>
          </TouchableOpacity>
        </>
      ) : (
        <>
          <CameraView
            key={lado}
            ref={cameraRef}
            style={styles.camera}
            facing={lado}
            onCameraReady={() => setCameraPronta(true)}
          />
          <TouchableOpacity style={styles.botao} onPress={trocarCamera} disabled={capturando}>
            <Text>Trocar câmera</Text>
          </TouchableOpacity>
          <TouchableOpacity
            style={[styles.botao, { opacity: cameraPronta && !capturando ? 1 : 0.5 }]}
            onPress={tirarFoto}
            disabled={!cameraPronta || capturando}
          >
            <Text>{capturando ? 'Capturando...' : 'Capturar'}</Text>
          </TouchableOpacity>
        </>
      )}
    </View>
  )
}

export default CameraCustom

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#000' },
  camera: { flex: 1 },
  botao: { backgroundColor: '#4ade9e', padding: 16, alignItems: 'center' },
})
```

### Como chamar no App.tsx

```tsx
import { View, StyleSheet } from 'react-native'
import CameraCustom from './components/CameraCustom'

export default function App() {
  return (
    <View style={styles.container}>
      <CameraCustom />
    </View>
  )
}

const styles = StyleSheet.create({
  container: { flex: 1 },
})
```

### Entendendo os novos recursos

| Recurso | Finalidade |
| --- | --- |
| `CameraView` | Exibe a câmera ao vivo |
| `useCameraPermissions()` | Consulta e solicita permissão |
| `useRef` | Permite acessar os métodos da câmera |
| `facing` | Define câmera frontal ou traseira |
| `onCameraReady` | Informa quando a câmera está pronta |
| `takePictureAsync()` | Captura uma fotografia |
| `disabled` | Impede interações enquanto a câmera não está pronta ou está capturando |

O preview da câmera é desmontado quando a fotografia é exibida. Ao trocar de lado, a chave do componente permite reiniciar o preview e aguardar novamente o evento `onCameraReady`.

## 9. Atividade prática — Meu álbum de fotos

Crie uma tela que permita:

1. Escolher uma foto de perfil pela galeria.
2. Tirar uma nova foto usando a câmera do sistema.
3. Exibir o preview da foto escolhida.
4. Selecionar até cinco imagens para um álbum.
5. Mostrar a quantidade de fotos selecionadas.
6. Remover uma imagem do álbum.
7. Apresentar feedback quando uma operação falhar.

**Desafio:** implemente uma câmera personalizada com alternância entre câmera frontal e traseira.

**Importante:** nesta aula as URIs estão no `useState`. Elas não são persistidas entre reinicializações do aplicativo. A persistência será abordada na aula de AsyncStorage.

## Documentação oficial

- [Expo ImagePicker — SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/imagepicker/)
- [Expo Camera — SDK 58](https://docs.expo.dev/versions/v58.0.0/sdk/camera/)
