# FitLife

Plano de treino de 5 dias (~40 min), com registro de séries, reps e carga salvo no próprio aparelho e, com login Google, também na nuvem.

- `index.html`: o app inteiro (plano, estilos e lógica)
- `icons/`: ícone do app, favicon e thumbnail de compartilhamento
- `fonts/`: Figtree (licença SIL OFL, em `fonts/OFL.txt`)
- `vendor/`: biblioteca de login do Firebase
- `firestore.rules`: cópia das regras publicadas no Firebase; cada pessoa só acessa os próprios treinos
- `manifest.webmanifest`: permite instalar o app na tela inicial

Os treinos ficam no `localStorage` com as chaves `treinoLogMaria`, `treinoRascunhoMaria` e `treinoContaMaria`. Não renomeie: o histórico já salvo depende delas. Na nuvem, cada treino é um documento em `usuarios/{uid}/treinos/{ts}`, e vale a versão alterada por último.

Fotos dos exercícios: free-exercise-db (domínio público).
