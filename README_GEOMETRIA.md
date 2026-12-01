# Protótipo geométrico de letras — Missão Inclusiva

## O que é
O protótipo usa a câmera e o MediaPipe para estimar letras do alfabeto manual de Libras. O arquivo [libras-rules.json](js/features/accessibility/libras-rules.json) contém 24 regras estáticas aproximadas. J e Z usam heurísticas de trajetória.

## Como funciona
Os 21 pontos da mão geram medidas de extensão, distância, curvatura, orientação do indicador e posição relativa das pontas do indicador e do médio. As faixas obrigatórias de algumas regras ajudam a separar D de G, L de Q, K de P e U de V e R. Entre as regras elegíveis, a maior pontuação precisa atingir 0,88 e superar a segunda por pelo menos 0,10. A confirmação continua em 1,5 segundo.

**A pontuação não é probabilidade de acerto.** As regras são aproximações e podem errar especialmente em gestos semelhantes, diferentes ângulos e mãos. Não usar para avaliar alunos ou ensinar sinais como se estivessem validados.

## Hospedagem
Arquivos estáticos, sem banco de dados, persistência ou backend. O MediaPipe continua sendo baixado de CDN e o modelo Hand Landmarker é carregado de um endereço externo; portanto, **a primeira execução exige conexão**. GitHub Pages e Vercel funcionam com HTTPS. Para testar localmente, execute `python3 -m http.server 8765` na pasta `TlCap` e abra `http://localhost:8765`.

## Próxima validação
Testar cada letra com diferentes pessoas, distâncias e iluminação, registrando falsos positivos. Ajustar os parâmetros do JSON somente com evidência. Para confiabilidade educacional, buscar referências de Libras e validação com pessoas fluentes.


## Expansão v0.2 (experimental)

Mantidas as 7 letras iniciais: A, B, D, I, L, V, Y.
Novas hipóteses: C, O, E, F, S, U, W, R.

**Atenção:** as novas regras são aproximações baseadas em landmarks e NÃO foram validadas com webcam, com diferentes mãos ou por especialista em Libras. Elas podem produzir falsos positivos e confusões. As letras que não constam no JSON não são reconhecidas. J e Z exigem reconhecimento de movimento e permanecem fora do escopo.

O classificador continua sem treinamento, persistência e backend. As pontuações não são probabilidades. Para testes, registre tanto a letra mostrada quanto qualquer classificação errada.


## Expansão v0.3 — alfabeto A–Z (experimental)

Foram adicionadas regras estáticas para G, H, K, M, N, P, Q, T e X. As letras J e Z receberam um detector simples de trajetória com janela temporal. Agora há entradas para todas as 26 letras.

**Limitações sérias:** os novos padrões são hipóteses, não dados de Libras validados. Algumas letras (especialmente M/N/T/S/E e P/K) podem ser indistinguíveis com os recursos geométricos atuais; nesse caso o algoritmo deve rejeitar em vez de adivinhar. Os detectores J/Z usam heurísticas de movimento, não reconhecedores certificados de sinais. Não utilize esta versão para ensinar ou avaliar a correção de Libras.

A confirmação continua em 1,5 segundo, e o sistema não depende de backend, calibração ou persistência. O carregamento inicial do MediaPipe ainda usa recursos externos.
