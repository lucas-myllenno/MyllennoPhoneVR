# MyllennoPhoneVR

Biblioteca em C# para jogos Unity 3D que utiliza os sensores de um smartphone para controlar a orientação e o movimento de câmeras em experiências de realidade virtual.

O projeto foi desenvolvido com Unity e permite habilitar ou desabilitar independentemente as rotações horizontal, vertical e diagonal da câmera.

## Funcionalidades

- Controle de rotação horizontal pela bússola;
- Controle de inclinação vertical pelo acelerômetro;
- Controle de inclinação diagonal pelo acelerômetro;
- Habilitação independente dos três tipos de movimento;
- Suavização da rotação da câmera;
- Suporte a modo de uso deitado;
- Movimento horizontal limitado no plano `X/Z`;
- Verificação de suporte aos sensores do dispositivo.

## Como funciona

`CameraVR` inicia a bússola do dispositivo e usa o acelerômetro para calcular os ângulos da câmera:

- A bússola fornece a rotação horizontal;
- O eixo `Z` do acelerômetro fornece a inclinação vertical;
- O eixo `X` do acelerômetro fornece a inclinação diagonal;
- `Quaternion.Slerp` suaviza a mudança entre a rotação atual e a rotação calculada;
- `movementCamera` aplica o deslocamento no plano horizontal.

O método `isSupported()` confirma o suporte ao acelerômetro e indica se a bússola está habilitada.

## Construção

O projeto é uma biblioteca `.NET` para Unity:

| Item | Valor |
| --- | --- |
| Tipo de saída | Library |
| Namespace | `MyllennoPhoneVR` |
| Assembly | `MyllennoPhoneVR.dll` |
| Framework | `.NET 2.0` |
| Tools | Visual Studio / MSBuild |
| Engine | Unity |

Há uma solução `MyllennoPhoneVR.sln` e um projeto `MyllennoPhoneVR/MyllennoPhoneVR.csproj`.

O projeto referencia `UnityEngine.dll` por um caminho local legado apontando para uma instalação do Unity no Windows. Esse caminho pode precisar ser atualizado no ambiente de compilação atual.

## Uso básico

```csharp
MyllennoPhoneVR.CameraVR cameraVR =
    new MyllennoPhoneVR.CameraVR(
        true,  // rotação horizontal
        true,  // rotação vertical
        true,  // rotação diagonal
        5.0f,  // velocidade de rotação
        1.0f,  // velocidade de movimento
        false  // modo deitado
    );

if (cameraVR.isSupported())
{
    transform.rotation = cameraVR.rotationCamera(transform.rotation);
    transform.position = cameraVR.movementCamera(transform.position);
}
```

## Métodos principais

- `isSupported()` verifica o suporte do dispositivo aos sensores utilizados;
- `rotationCamera(Quaternion)` calcula e suaviza a rotação da câmera;
- `movementCamera(Vector3)` aplica o deslocamento configurado no plano horizontal.

## Estrutura

```text
MyllennoPhoneVR/
├── MyllennoPhoneVR/
│   ├── CameraVR.cs
│   ├── Properties/
│   └── MyllennoPhoneVR.csproj
└── MyllennoPhoneVR.sln
```

## Observações

- O projeto depende de sensores presentes em dispositivos móveis;
- Alguns comportamentos dependem das permissões e da disponibilidade da bússola;
- Os valores calculados podem variar conforme o dispositivo e o ambiente;
- O código foi escrito para uma versão antiga do Unity e de C#.

## Licença

Distribuído sob a licença MIT. Consulte [LICENSE](LICENSE).
