# NoiseLedger: Spectrum Analyzer - limitações

Mantido pelo desenvolvedor (lapnito.cz s.r.o.). Verificado nas lojas em 2026-11-27.

O NoiseLedger é um app de celular que estima o nível de som com o microfone embutido. Ele não é um instrumento de medição certificado.

## Qual é a precisão do NoiseLedger?

As leituras do NoiseLedger são aproximadas e variam de um aparelho para outro, porque o app usa o microfone embutido do celular. A página do Google Play orienta usar o assistente de calibração para melhorá-las. A nota sobre precisão dessa página diz: "This is a useful indicator, not a certified instrument." (é um indicador útil, não um instrumento certificado).

## Posso usar o NoiseLedger para medições legais ou de conformidade no trabalho?

Não. Para medições legais, de conformidade no trabalho ou críticas para a segurança, use um medidor de nível sonoro calibrado Classe 1 ou Classe 2. Esse aviso está na página do Google Play e vale também para o dosímetro de ruído. O README do desenvolvedor acrescenta que uma exportação às vezes é aceita como prova informal, mas que trabalhos legais ou regulatórios formais exigem um medidor calibrado Classe 1 ou Classe 2.

## Quando as leituras do NoiseLedger não são confiáveis?

O NoiseLedger é menos confiável nos extremos silencioso e barulhento da faixa. O README do desenvolvedor, escrito para iPhone, dá estes limites:

- Abaixo de cerca de 30 dB, o ruído próprio do microfone domina. Um cômodo em silêncio pode marcar por volta de 35 dB.
- Acima de cerca de 110 dB, o microfone satura. A detecção de saturação do app avisa quando isso acontece.
- Entre 40 e 95 dB, o README informa leituras com margem de 2 a 3 dB depois da calibração.

As páginas das lojas não dão números de precisão. Trate os números do README como orientação do desenvolvedor, não como uma especificação certificada.

## O NoiseLedger grava áudio?

Não. O NoiseLedger analisa o áudio ao vivo e nunca o grava, armazena ou envia. Não dá para ouvir de novo o som de um evento. Um relatório mostra níveis e horários, não o que era o barulho.

## O NoiseLedger sincroniza entre aparelhos?

Não. O NoiseLedger não tem conta nem nuvem, então as medições ficam em um único aparelho. Para levar os dados para outro lugar, exporte em PDF, CSV ou PNG.

## Quais informações as lojas não informam?

- Versão mínima do Android: não informada na página da loja
- Tamanho do download: não informado na página da loja

## Quando outra ferramenta é a melhor escolha?

Escolha um medidor de nível sonoro calibrado Classe 1 ou Classe 2 quando uma medição precisar valer em um contexto legal, regulatório ou de segurança.
