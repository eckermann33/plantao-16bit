# Plantão 16-bit

Simulador de casos clínicos em pixel art, pra treinar anamnese, exame físico, exames e diagnóstico.

Jogar: https://eckermann33.github.io/plantao-16bit/

## De onde vem o conteúdo médico

Tudo sai de `fichas.js`: 19 casos fixos, cada um com as fontes citadas. A IA não escreve texto médico. Ela só recebe o que o jogador digitou e devolve o número do item da ficha que corresponde. Se nada corresponde, o jogo diz que não consta.

As fichas foram escritas com ajuda de IA a partir das fontes e **ainda não foram revisadas por um professor**. Para registrar uma revisão, acrescente na ficha `revisado:'Nome, data'`.

## IA

Um Cloudflare Worker guarda as chaves e tenta modelos grátis em ordem. Nunca coloque chave neste repositório.

Pacientes fictícios, só pra estudo. Não escreva dados de pacientes reais.
