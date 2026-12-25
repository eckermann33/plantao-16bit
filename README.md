# Plantão 16-bit

Simulador de casos clínicos em pixel art, pra treinar anamnese, exame físico, exames e diagnóstico.

Jogar: https://eckermann33.github.io/plantao-16bit/

## De onde vem o conteúdo médico

- **Banco de casos** (`fichas.js`): sintomas, exames, diagnóstico e explicação vêm de fichas com fontes. A IA faz a fala do paciente ao vivo, sem receber o diagnóstico, e liga a pergunta ao item da ficha.
- **Caso inédito (IA)**: a ficha inteira é gerada na hora e não é conferida. O jogo avisa.

As fichas foram escritas com ajuda de IA e **ainda não foram revisadas por um professor**. Para registrar uma revisão, acrescente na ficha `revisado:'Nome, data'`.

## IA

Um Cloudflare Worker guarda as chaves e tenta modelos grátis em ordem. Nunca coloque chave neste repositório.

Pacientes fictícios, só pra estudo. Não escreva dados de pacientes reais.
