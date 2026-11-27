# Animações Explícitas no Jetpack Compose

Projeto demonstrativo da disciplina **Programação para Dispositivos Móveis** (Kotlin + Jetpack Compose + Material 3).

Nas animações **explícitas** o código decide quando, como e em que ordem o movimento acontece — normalmente em corrotinas. Elas permitem encadear, rodar em paralelo, interromper e reagir a gestos.

## Como abrir

1. Descompacte o `.zip` e abra a pasta `AnimacoesExplicitas` no **Android Studio** (Ladybug ou mais recente).
2. Aguarde a sincronização do Gradle.
3. Execute em emulador ou aparelho com **Android 16.0 (API 26)** ou superior.

## Estrutura

```
app/src/main/java/com/pdm/anim_explicita_demo/
├── MainActivity.kt            → ponto de entrada; guarda o estado do tema claro/escuro
└── ui/
    ├── theme/Theme.kt         → paleta claro/escuro com troca ANIMADA de cores
    ├── components/Comuns.kt   → DemoCard, cabeçalho, entrada escalonada, bloco de código
    └── screens/TelaExplicitas.kt     → todas as demonstrações deste projeto
```

Cada demonstração fica em um **card** com descrição, a API usada e o botão **"Ver código"**,
que exibe o trecho essencial com destaque de sintaxe.

## Conteúdo

| Demo | API |
|---|---|
| Validação com tremor | `Animatable.animateTo` em sequência |
| Bolha elástica (arrastar e soltar) | `Animatable<Offset>` + `pointerInput` / `detectDragGestures` |
| Flashcard 3D | `Animatable` + `graphicsLayer.rotationY` |
| Rastreio de pedido | `updateTransition` (cor, progresso, rotação, tamanho) |
| Coreografia sequencial × paralela | `Animatable` + `coroutineScope { launch }` |
| Meta de estudos (anel) | `Animatable` + `Canvas` (interrompível) |
| Batimento cardíaco | `LaunchedEffect(chave)` + `while (isActive)` |
| Carregadores e skeleton | `rememberInfiniteTransition`, `StartOffset` |

## Extras
- Tema claro/escuro com transição suave de cores (botão no cabeçalho).
- Entrada escalonada dos cards.

## Sugestões de atividades
1. Em *Validação com tremor*, o PIN correto é **2026**. Troque o tremor horizontal por um vertical.
2. No *Rastreio de pedido*, adicione uma quinta etapa ("Avaliado") e uma nova propriedade animada.
3. Na *Coreografia*, crie um terceiro botão que rode "Mover" e "Girar" juntos e depois "Crescer" e "Colorir".
4. Reescreva o *Batimento cardíaco* com `rememberInfiniteTransition` + `keyframes`. O que se perde?

## Versões
Kotlin 2.0.21 · AGP 8.7.2 · Gradle 8.9 · Compose BOM 2024.10.01 · Material 3 · minSdk 26 · targetSdk 35

