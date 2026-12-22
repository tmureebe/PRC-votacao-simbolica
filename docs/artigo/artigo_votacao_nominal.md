---
title: "Votação nominal como regra no Plenário da Câmara dos Deputados"
subtitle: "Desenho regimental, custo em tempo e uso público dos registros"
date: "21 de dezembro de 2026"
lang: pt-BR
header-includes:
  - \usepackage{float}
  - \floatplacement{figure}{H}
  - \usepackage{caption}
  - \usepackage{needspace}
  - \captionsetup{labelformat=empty,font=small,skip=6pt}
  - \renewcommand{\arraystretch}{1.12}
---

## Resumo {.unnumbered}

Em cada quatro decisões tomadas pelo Plenário da Câmara dos Deputados entre 2025 e outubro de 2026, cerca de três não deixaram registro de como votou cada deputado. Este artigo examina uma minuta de projeto de resolução que torna nominal toda votação ostensiva do Plenário e responde a três perguntas: como a regra funcionaria, quanto tempo custaria e o que os registros permitiriam fazer. A minuta abre a coleta eletrônica durante as falas, exige que o objeto fique disponível por ao menos 60 segundos, encerra a votação automaticamente e reserva 30 segundos para contestação. O custo foi estimado aplicando essas regras às 2.135 decisões do período, com tempos extraídos de notas taquigráficas de 22 sessões e 2.000 sorteios das premissas incertas. A mediana é de 5 horas a mais em 2025 (faixa de -16 a +23) e de 14 nos dez meses de 2026 (+7 a +21), diante de 717 horas de sessões deliberativas em 2025. Dois efeitos se opõem: registrar as votações hoje simbólicas custa cerca de 18 horas por período, e encerrar automaticamente as que já são nominais pode devolver tempo. O tamanho dessa devolução ainda não foi medido e decide o resultado. O custo não inviabiliza a reforma, mas recomenda medir antes de aplicá-la e acompanhar cada etapa depois. Discutem-se ainda ajustes na minuta e aplicações para acompanhamento de mandatos, com proteção de dados e uso auditável de inteligência artificial.

**Palavras-chave:** votação nominal; votação simbólica; transparência legislativa; processo legislativo; simulação; dados abertos.

## Abstract {.unnumbered}

Roughly three out of four decisions taken by the floor of Brazil's Chamber of Deputies between 2025 and October 2026 left no record of how each member voted. This article examines a draft resolution that would make every open floor vote a recorded vote, and asks how the rule would work, how much time it would take, and what the records would make possible. Under the draft, electronic voting opens while members are still speaking, the question must be available for at least 60 seconds, voting closes automatically, and 30 seconds are reserved for objections. We estimate the time cost by applying these rules to the 2,135 decisions of the period, using durations taken from official transcripts of 22 sessions and 2,000 draws of the uncertain assumptions. The median is 5 additional hours in 2025 (range -16 to +23) and 14 in the first ten months of 2026 (+7 to +21), against 717 hours of deliberative sessions in 2025. Two effects pull in opposite directions: recording votes that are now symbolic costs about 18 hours per period, while automatic closing of votes that are already recorded may give time back. The size of that gain has not been measured and determines the outcome. The cost does not make the reform unworkable, but it supports measuring before the rule takes effect and monitoring each stage afterwards. The article also discusses amendments to the draft and applications for monitoring representatives, with data protection and auditable use of artificial intelligence.

**Keywords:** roll-call voting; voice voting; legislative transparency; legislative procedure; simulation; open data.

# 1. Introdução

Quando o Plenário aprova a retirada de um projeto da pauta, adia uma votação ou concede urgência, ele decide o caminho da matéria. Se a votação é simbólica, o cidadão pode saber o que foi decidido e continuar sem saber como votou o deputado que o representa. A lacuna também atinge o parlamentar que divergiu e quer prestar contas dessa posição.

Este artigo reúne em um só texto o estudo de uma proposta para fechar essa lacuna: tornar nominal toda votação ostensiva do Plenário da Câmara, de mérito ou de procedimento, preservadas as votações secretas que a Constituição admite. Três perguntas organizam o trabalho:

1. Que regras permitem registrar cada voto sem paralisar a pauta?
2. Quanto tempo essas regras acrescentariam às sessões reais?
3. O que cidadãos, imprensa e pesquisa poderiam fazer com os registros?

O registro não produz responsabilização por si só. Fox observa que transparência e *accountability* não andam juntas automaticamente e que o elo depende de quem recebe a informação e do que pode fazer com ela [1]. O voto nominal é tratado aqui como infraestrutura: condição para que a cobrança seja possível, sem garantia de que ela ocorra.

O estudo é exploratório. Combina análise documental, especificação de regras e simulação sobre dados oficiais. Não mede o efeito de uma reforma já adotada, porque ela não existe. A minuta examinada é a de dezembro de 2026 [2]. Ela mantém o rito e os prazos da versão revisada de novembro; as anteriores tinham outro rito e outros custos, resumidos no Apêndice D.

# 2. O que hoje se decide sem registro

## 2.1 A regra atual

O Regimento Interno admite dois processos de votação ostensiva. No simbólico, quem preside convida os favoráveis a permanecerem como se acham e proclama o resultado. No nominal, cada deputado registra seu voto no sistema eletrônico. O simbólico é a regra das matérias comuns, e o nominal depende de exigência de quórum, requerimento ou verificação com apoiamento. O art. 186, § 1º, chega a vedar a votação nominal de requerimentos verbais [3].

## 2.2 Quantas decisões ficam sem lista de votos

O arquivo oficial de votações registra 2.041 ocorrências no Plenário em 2025 e 1.396 em 2026, até outubro [4]. Nem toda ocorrência é uma decisão: muitas apenas refletem, na ficha de uma proposição, o que se decidiu em outra. Retirados esses reflexos e duas escolhas por voto secreto, restam 1.207 decisões em 2025 e 928 em 2026.

Das 2.135 decisões, **1.581 (74%) não têm lista de votos**. A parcela com registro nominal foi de 35% em 2025 e de 14% em 2026. A Figura 1 mostra que a falta de registro se concentra em dois tipos: a redação final, com 472 de 480 decisões sem lista, e o requerimento de urgência, com 325 de 406. A primeira costuma ser uma formalidade. A segunda acelera a tramitação e pode levar a matéria diretamente ao Plenário.

![Figura 1 — Decisões do Plenário com e sem lista de votos, por tipo. "Texto principal e afins" inclui projetos, substitutivos, medidas provisórias e preferências. Fonte: Dados Abertos da Câmara; classificação automática do estudo.](../../resultados/figuras/1_decisoes_por_tipo.png){width=100%}

Uma sessão recente confirma a ordem de grandeza. Em 2 de dezembro de 2026, a Ordem do Dia registrou 33 decisões, das quais 5 (15%) aparecem no índice de votação eletrônica. Das 16 urgências decididas naquele dia, 2 têm lista de votos [5].

## 2.3 Nem sempre se sabe o que foi votado

O problema não termina na falta de nomes. Entre os 304 requerimentos que não são de urgência, 285 (94%) aparecem no arquivo anual apenas como "Aprovado o Requerimento" ou "Rejeitado o Requerimento", sem dizer o que se pedia. Em 177 deles houve votação nominal: há a lista de quem votou "sim" e "não", mas o registro não informa a quê. A documentação da própria Câmara reconhece a dificuldade de identificar o objeto votado [6].

Por isso a proposta trata duas coisas como inseparáveis: registrar quem votou e registrar o que estava em votação.

# 3. A proposta

## 3.1 Caminho normativo e alcance

A Constituição atribui à Câmara a competência para elaborar seu regimento, e o art. 216 deste prevê alteração por projeto de resolução [3, 7]. A troca do processo de votação ostensiva pode, em princípio, seguir esse caminho, sem emenda constitucional e sem mexer em quóruns. A conclusão não dispensa revisão jurídica das remissões afetadas.

A minuta alcança somente o Plenário. Comissões mantêm suas regras. Despachos da Presidência, decurso de prazo e efeitos de decisões anteriores não viram votação, mas passam a ser registrados com seu fundamento. O voto secreto continua nas hipóteses constitucionais, reduzidas pela Emenda nº 76, de 2013 [8]. Aprovações hoje tácitas, como a da redação final em certos casos, passam a exigir uma confirmação nominal.

## 3.2 Como funcionaria uma votação

1. A Mesa disponibiliza o texto exato, a pergunta, o efeito de "sim" e de "não", o rito e a regra de quórum. A coleta abre nesse momento.
2. Discussão, encaminhamentos e orientações seguem normalmente, com a coleta já aberta. O deputado vota pelo celular, em sessão autenticada, ou por outro canal autorizado, e pode mudar o voto até o fim.
3. O sistema encerra a coleta sozinho quando as falas terminam e o prazo mínimo se cumpre, o que ocorrer por último. A Presidência não pode antecipar nem prolongar.
4. Apura-se o quórum e exibe-se o resultado. Correm 30 segundos para contestação antes da matéria seguinte.
5. Os votos individuais são publicados em até 60 segundos da proclamação, em página pública e em formato aberto.

Silêncio, presença na sessão e orientação de bancada nunca contam como voto. Se faltar quórum, a decisão fica pendente, e não rejeitada.

\needspace{16\baselineskip}

| Parâmetro | Rito abreviado | Rito ordinário |
|----------------------------------|---------------------------------|---------------------------------|
| Quando se aplica | Regra geral, inclusive mérito de lei ordinária | Quórum especial, autorização ou responsabilização, ou conversão |
| Prazo mínimo com o objeto disponível | 60 s por item; 120 s por bloco | 180 s de coleta |
| Encerramento | Automático, após as falas e o prazo | Automático, após as falas e o prazo |
| Contestação | 30 s após a exibição do resultado | 30 s após a exibição do resultado |
| Publicação dos votos | Até 60 s da proclamação | Até 60 s da proclamação |

Table: Tabela 1 — Parâmetros da minuta. São escolhas normativas, ainda não validadas em operação. Fonte: minuta, arts. 184-B a 184-G e art. 4º.

## 3.3 Garantias

**Conversão.** Qualquer deputado pode pedir o rito ordinário. A conversão é obrigatória se tiver apoio de 6% da composição da Casa, hoje 31 deputados, contados individualmente ou por líderes e sem duplicidade. Se o apoio chegar durante a coleta, somam-se 180 segundos ao prazo, e os votos já dados continuam valendo e podem ser alterados.

**Blocos restritos.** Até dez dispensas de leitura ou de impressão da mesma classe podem compartilhar uma coleta. Basta um deputado para retirar um item do bloco. Urgência, adiamento, retirada de pauta e mérito ficam fora.

**Objeto estável.** Qualquer mudança no texto ou no sentido das respostas cancela a coleta e recomeça tudo, sem aproveitar votos. Não há duas coletas simultâneas.

**Falhas.** Qualquer deputado pode reclamar por canal independente do equipamento afetado. Conforme o caso, a coleta é retomada com o tempo restante ou anulada e repetida. Se a falha persistir, faz-se chamada nominal: nunca se volta ao processo simbólico.

**Implantação em data certa.** A regra vale para todas as deliberações ostensivas do Plenário a partir da primeira sessão deliberativa depois de 180 dias da publicação. Nesse prazo, a Mesa publica um plano, faz exercícios sem efeito deliberativo e divulga o relatório deles. Depois, avalia o funcionamento todos os anos.

# 4. Como o custo em tempo foi estimado

## 4.1 Dados

**Sessões reais.** A simulação recalcula cada sessão do período com as decisões que ela teve. São 110 sessões em 2025, com mediana de 8 decisões, e 68 em 2026, com mediana de 14. Uma em cada dez passa de 22 decisões em 2025 e de 23 em 2026.

**Duração das votações nominais.** Das notas taquigráficas de 22 sessões de 2025 extraíram-se 96 intervalos entre a abertura e o encerramento da votação. As sessões são as das duas primeiras datas de cada mês com placar registrado (Apêndice A). A média é de 13,6 minutos e a mediana, de 12. Os horários das notas vêm em segmentos de quatro minutos, e a simulação sorteia a posição dentro deles.

![Figura 2 — Duração das 96 votações nominais medidas em 2025, com resolução de quatro minutos. Fonte: notas taquigráficas da Câmara.](../../resultados/figuras/2_intervalos_nominais.png){width=82%}

**O que ocupa esse tempo.** Enquanto a votação está aberta, as notas registram 132 palavras por minuto, ritmo de fala quase contínua. Cerca de 62% das palavras são da Presidência ou de falas com orientação de bancada; o restante são outras intervenções. A separação é automática, por expressões do texto, e aproximada.

**Duração do ato simbólico.** As notas contêm 155 atos simbólicos, com mediana de 22 palavras. Reportagens descrevem episódios de cinco, 18 e 23 segundos [9, 10]. A simulação converte o texto de cada ato em tempo de fala e soma uma pausa de 2 a 15 segundos.

## 4.2 Cálculo

Para cada decisão, comparam-se os tempos nos dois sistemas. O que é igual em ambos fica fora da conta. Numa votação hoje simbólica, com fala $f$ que pode ocorrer durante a coleta e ato simbólico $s$:

$$
T_{\text{atual}} = f+s, \qquad T_{\text{novo}} = \max(w,\; a+f) + e + q + c .
$$

Numa votação hoje nominal, com intervalo $O$:

$$
T_{\text{atual}} = O+q, \qquad T_{\text{novo}} = \max(w,\; \rho\, O) + e + q + c .
$$

Aqui $w$ é o prazo mínimo (60 s no rito abreviado e 180 s no ordinário), $a$ o anúncio, $q$ a apuração, $c$ os 30 s de contestação e $e$ os 180 s acrescentados quando a conversão ocorre durante a coleta.

O parâmetro $\rho$ é a **parcela preservada**: quanto do intervalo nominal de hoje continuará necessário quando o encerramento for automático. Se todas as falas e esperas atuais persistirem, $\rho=1$ e a nova regra só acrescenta os 30 s de contestação. Se restarem apenas a Presidência e as orientações de bancada, $\rho$ fica em torno de 58%.

## 4.3 Incerteza

O que não se conhece é sorteado. Cada um dos 2.000 sorteios escolhe um valor para cada premissa da Tabela 2, reamostra as 22 sessões com intervalos medidos e recalcula todas as sessões do período. Todos os cenários usam os mesmos sorteios, o que torna as diferenças entre eles comparáveis. Os resultados aparecem como mediana e faixa entre os percentis 5 e 95 (P5 a P95).

| Premissa | Faixa | Origem |
|----------------------------------|--------------------------|----------------------------------------|
| Parcela preservada das nominais | 58% a 100% | Piso medido nas notas (Presidência e orientações); teto: nada muda |
| Fala simultânea à coleta | Reamostrada | Notas, desde o anúncio da votação |
| Pausa no ato simbólico | 2 a 15 s | Hipótese |
| Anúncio e apuração | 5 a 15 s cada | Hipótese |
| Ritmo de fala | 130 a 150 palavras/min | Hipótese, próxima ao ritmo das notas |
| Conversão das hoje nominais | 0 a 75%, centro em 25% | Hipótese |
| Conversão das hoje simbólicas | 0 a 15%, centro em 2% | Hipótese |
| Decisões simbólicas fora da base | 0 a 15% a mais | Hipótese; as notas têm mais atos que a base |

Table: Tabela 2 — Premissas sorteadas. Fonte: elaboração do estudo.

**A faixa não é margem de erro de pesquisa.** Ela mostra como o resultado varia dentro das premissas escolhidas, e mudaria com outras.

# 5. Resultados

## 5.1 Custo total

\needspace{14\baselineskip}

| Mediana (P5 a P95) | 2025 | 2026 até outubro |
|------------------------------------------------|-------------------------:|-------------------------:|
| Horas acrescentadas no período | +5 (-16 a +23) | +14 (+7 a +21) |
| Parte das votações hoje simbólicas, em horas | +18 (+15 a +21) | +18 (+15 a +21) |
| Parte das votações hoje nominais, em horas | -13 (-34 a +5) | -4 (-10 a +1) |
| Minutos por 100 decisões | +22 (-77 a +108) | +86 (+45 a +125) |
| Minutos na sessão mediana | +3 (-1 a +10) | +12 (+8 a +17) |
| Minutos na sessão do percentil 90 | +18 (+12 a +26) | +27 (+20 a +35) |
| Minutos na sessão mais carregada | +33 (+26 a +47) | +43 (+34 a +55) |

Table: Tabela 3 — Tempo acrescentado pela minuta. Valor negativo significa economia. Os percentis de cada linha são calculados separadamente e não se somam. Fonte: simulação.

**O custo provável é pequeno diante das horas de Plenário, e em 2025 nem o sinal está definido.** As sessões deliberativas somaram 717 horas naquele ano [11]; a faixa estimada vai de -2,3% a +3,2% desse total. Em 38% dos sorteios de 2025 a regra nova saiu mais rápida que a atual. Em 2026 ela acrescentou tempo em praticamente todos.

Dois efeitos opostos explicam os números:

- **Registrar as votações hoje simbólicas custa cerca de 18 horas em cada período**, ou cerca de 1,3 minuto por decisão. É a parte mais firme da estimativa.
- **Encerrar automaticamente as votações que já são nominais pode devolver tempo.** Hoje elas ficam abertas 13,6 minutos em média. Esse ganho vem do encerramento automático e existiria mesmo sem extinguir a votação simbólica.

O ano de 2025 teve mais votações nominais a encurtar; por isso seu custo líquido é menor.

O peso se distribui de modo desigual. A sessão mediana fica 3 minutos mais longa em 2025 e 12 em 2026, mas a mais carregada fica 33 e 43. A média anual não mostra esse aperto.

## 5.2 O que pesa em cada regra

![Figura 3 — Minutos acrescentados por 100 decisões em cada cenário: mediana e faixa de 5% a 95%. À direita da linha vertical, a proposta demora mais. Os números estão no Apêndice E. Fonte: simulação.](../../resultados/figuras/3_cenarios.png){width=100%}

- **A espera para contestação é a regra que mais pesa.** Se os 30 segundos corressem sem impedir o anúncio da matéria seguinte, o custo cairia cerca de 50 minutos por 100 decisões.
- **O prazo mínimo vem depois.** Passá-lo de 60 para 90 segundos acrescentaria 25 minutos por 100 decisões na composição de 2025 e 32 na de 2026. Reduzi-lo pouparia tempo e aumentaria o risco de falta de quórum.
- **Coletar durante as falas economiza tempo.** Com o rito das versões anteriores, em que as falas vinham antes, o custo seria de +64 e +100 minutos por 100 decisões, contra +22 e +86 na minuta atual.
- **Os blocos quase não alteram a conta.** Nenhum registro do período menciona dispensa de leitura ou de impressão, as únicas matérias agrupáveis na minuta; as oito dispensas citadas são de interstício. Algumas podem estar entre os requerimentos sem objeto identificado. Um estudo anterior testou as 512 formas de agrupar dez itens de uma pauta sintética, e a escolhida economizou cerca de um minuto por 100 decisões, sem ganho consistente entre cenários.
- **A redação final é o maior volume isolado.** Ela responde por 35% das decisões sem registro em 2025 e 25% em 2026. A minuta exige votação própria para cada uma.

## 5.3 O que decide o resultado

![Figura 4 — Horas acrescentadas conforme a parcela preservada do intervalo nominal. Linha: mediana; área: faixa de 5% a 95%. Fonte: simulação.](../../resultados/figuras/4_parcela_preservada.png){width=82%}

A parcela preservada explica sozinha 89% da variação do resultado de 2025 e 73% da de 2026. Com a composição de 2025, a proposta empata com o sistema atual se cerca de 75% do intervalo continuar necessário, e cada dez pontos a mais custam 9,6 horas por ano. Com a composição de 2026, ela acrescenta tempo em quase toda a faixa testada.

Essa parcela não foi medida. Cronometrar vídeos de votações nominais, separando falas obrigatórias, falas livres e espera, melhoraria a estimativa mais do que refinar qualquer outra premissa.

## 5.4 Quórum

A Constituição exige a presença da maioria absoluta, 257 deputados, para deliberar [7]. A sessão mediana teve 403 votantes por votação nominal em 2025 e 417 em 2026. Esses números vêm de votações que alcançaram quórum. Não se sabe quantos deputados estavam disponíveis nas simbólicas, porque elas não registram participantes.

A Tabela 4 testa presenças menores nessas votações, combinadas com tempos de resposta hipotéticos, pois não há registro público do painel que permita medi-los.

\needspace{20\baselineskip}

| Resposta mediana | Presença nas hoje simbólicas | Sem quórum na 1ª coleta | Pendentes | Horas a mais |
|------------------|-------------------------:|---------------------:|---------------:|-----------------:|
| 5 s | 100% | 0,0 | 0,0 | 0,0 |
| 10 s | 100% | 0,0 | 0,0 | 0,0 |
| 20 s | 100% | 0,8 | 0,0 | 0,9 |
| 30 s | 100% | 7,7 | 0,0 | 8,5 |
| 5 s | 85% | 0,0 | 0,0 | 0,0 |
| 10 s | 85% | 0,1 | 0,0 | 0,1 |
| 20 s | 85% | 4,5 | 0,0 | 4,9 |
| 30 s | 85% | 20,3 | 0,1 | 22,3 |
| 5 s | 70% | 8,1 | 8,1 | 8,9 |
| 10 s | 70% | 9,5 | 8,1 | 10,5 |
| 20 s | 70% | 29,9 | 8,1 | 32,9 |
| 30 s | 70% | 51,7 | 9,5 | 56,8 |

Table: Tabela 4 — Falta de quórum por 100 decisões, com a composição de 2026. A presença é relativa à das votações nominais. As horas somam-se às da Tabela 3. Fonte: simulação.

**O risco está na presença, mais do que na velocidade do voto.** Com presença igual à das nominais e resposta mediana de até 10 segundos, a falta de quórum é rara. Se a presença nas votações hoje simbólicas for 30% menor, de 8 a 9 em cada 100 decisões ficariam pendentes mesmo após uma segunda tentativa. Nesse caso, a reforma não criaria a ausência: tornaria visível uma que já existe.

# 6. Viabilidade e implantação

## 6.1 A pergunta certa

A proposta não precisa ser mais rápida que a votação simbólica. Precisa caber na pauta sem comprometer prazos, participação e capacidade de decidir. Pelos resultados, o acréscimo anual é administrável por programação. O risco está nos dias em que várias matérias, textos novos e pedidos de conversão se acumulam perto de um prazo: horas livres em outra semana não ajudam.

## 6.2 Capacidade técnica

A Câmara já vota por aplicativo e por biometria [12], e seu plano de gestão prevê evoluir o Infoleg e os postos de votação, inclusive em acessibilidade [13]. Essa base torna a proposta plausível, mas não comprova que ela suporte encerramento automático e coletas sucessivas. Uma declaração de voto de outubro de 2025 relata dificuldade com o Infoleg e ausência de registro [14]. É um caso individual, suficiente para mostrar por que a contingência deve ser exercitada.

O teste decisivo é o do ciclo completo: cada deputado consegue ler, decidir, votar e receber o comprovante dentro do prazo, com os aparelhos e as necessidades reais de acessibilidade? O custo financeiro não foi estimado, por falta de dados.

## 6.3 Riscos de operação

- **Votar antes de ouvir.** Com a coleta aberta durante as falas, um deputado pode votar sem acompanhar o debate. A possibilidade de mudar o voto até o fim atenua o problema, sem eliminá-lo. Isso já ocorre nas votações nominais atuais, em que as falas correm com o painel aberto.
- **Obstrução.** Um grupo com 31 apoios pode converter muitas votações. A simulação inclui conversões, mas não prevê reação estratégica nem novos requerimentos.
- **Presença contínua.** Mais votações nominais exigem atenção mais constante dos deputados, com efeito incerto sobre a participação.

## 6.4 Ajustes sugeridos na minuta

Os resultados e a leitura do texto indicam quatro pontos a rever antes do protocolo:

1. **Contestação sem parar a pauta (art. 184-F, § 3º).** Permitir que a matéria seguinte seja anunciada, e sua coleta aberta, enquanto correm os 30 segundos. A reclamação continuaria possível, e o resultado ficaria provisório até o fim do prazo. É a mudança com maior economia, mas exige compatibilização com o art. 187, § 3º, do Regimento.
2. **Conversão antes da abertura (arts. 184-B, § 3º, e 184-C, § 2º).** O texto prevê apoio reunido antes da abertura, mas abre a coleta no mesmo instante em que divulga o objeto. Para item individual, quase não há momento anterior. Convém prever divulgação prévia ou suprimir a hipótese.
3. **Mínimo de 30 segundos (art. 4º, II).** Como a coleta abre junto com a divulgação, o prazo de 60 segundos do inciso I sempre prevalece. O de 30 segundos fica sem efeito prático e pode confundir.
4. **Redação final.** Avaliar se redações finais sem emendas nem contestação poderiam ser votadas em bloco, com retirada a pedido de um deputado. Reduziria o maior volume de coletas, ao custo de uma manifestação única para vários textos.

## 6.5 Sequência recomendada

1. **Medir já.** Cronometrar em vídeo votações nominais recentes e contar os presentes durante votações simbólicas. Não depende de mudança normativa.
2. **Exercícios nos 180 dias.** Refazer pautas passadas com o novo rito, incluindo votações de mérito, conversões frequentes e falhas. O Apêndice C lista as medições.
3. **Correções antes da data de início**, com base no relatório dos exercícios.
4. **Avaliação anual**, com revisão das regras por projeto de resolução.

A data certa evita que a mudança fique parada em uma etapa intermediária. Em troca, o primeiro uso com efeito real já alcança toda a pauta. Por isso os exercícios precisam reproduzir sessões carregadas, e não apenas demonstrar o sistema.

# 7. Do voto à informação

## 7.1 O que cada registro precisa conter

Um "sim" isolado diz pouco. Pode significar aprovar um texto, suprimir um artigo ou adiar a decisão. O registro útil liga oito elos: pergunta, texto e versão, efeito de cada resposta, voto individual, apuração, resultado, consequência na tramitação e correções posteriores.

O art. 184-G da minuta obriga a publicar esses elementos em formato aberto, com identificadores permanentes. Três cuidados evitam leituras erradas:

- **Voto em bloco é uma só manifestação.** Dez itens votados juntos não equivalem a dez comparecimentos.
- **Correção não apaga o passado.** A versão anterior continua consultável, e a votação anulada fica marcada como tal.
- **Ausência de registro não é posição.** Não significa abstenção, obstrução nem falta física.

## 7.2 O que continuará fora

Mesmo com registro integral, ficam de fora as votações secretas, as negociações não documentadas, as razões pessoais e a decisão de não pautar uma matéria. Votações simbólicas do passado não podem ser convertidas em votos presumidos. Orientação partidária também não substitui o voto de cada um.

# 8. Aplicações

As ferramentas desta seção são propostas. Nenhuma foi construída ou testada com usuários.

## 8.1 Perfil de atuação

Os registros permitem descrever o comportamento documentado de um parlamentar: posições de mérito por tema, escolhas de procedimento, participação, iniciativas, relação com a orientação da bancada e mudanças ao longo do tempo. O caso mais esclarecedor é o de quem defende um projeto em público e vota pela sua retirada de pauta. Hoje isso só pode ser demonstrado quando a votação é nominal e o objeto está identificado.

O perfil descreve atos, não a pessoa. Número de projetos não mede contribuição, fidelidade partidária não é defeito nem virtude, e votar de forma diferente em duas versões de um texto não é necessariamente incoerência. Candidatos sem mandato anterior devem aparecer como "sem histórico comparável", nunca com posição presumida.

## 8.2 Acompanhamento pelo cidadão

Um aplicativo poderia mostrar, para os deputados e temas que a pessoa escolher seguir, uma linha do tempo com o que foi decidido, o efeito, o voto, o resultado e a fonte. Um aviso sobre urgência diria que o deputado apoiou acelerar a tramitação, e não que aprovou o conteúdo. Correções gerariam novo aviso.

## 8.3 Comparação de alinhamento

O usuário responde às mesmas perguntas votadas no Plenário e atribui pesos aos temas. Para uma cesta de decisões $J$, com pesos $w_j$, e o subconjunto $K_p$ em que o parlamentar $p$ votou "sim" ou "não" sobre a mesma pergunta, calculam-se alinhamento e cobertura:

$$
A_p=100\,\frac{\sum_{j\in K_p}w_j\,\mathbf{1}(u_j=v_{pj})}{\sum_{j\in K_p}w_j},
\qquad
C_p=100\,\frac{\sum_{j\in K_p}w_j}{\sum_{j\in J}w_j}.
$$

Os dois números precisam andar juntos. No exemplo da Figura 5, o parlamentar B tem alinhamento maior, porém calculado sobre um quinto da cesta. Conforme os itens desconhecidos, sua concordância total poderia ir de 18% a 98%.

![Figura 5 — Exemplo fictício: alinhamento alto pode ter pouca evidência. Fonte: elaboração do estudo.](../../resultados/figuras/5_alinhamento_cobertura.png){width=88%}

Regras mínimas para uma comparação honesta:

- separar mérito de procedimento;
- não situar abstenção ou ausência entre "sim" e "não";
- impedir que uma matéria com vinte incidentes pese vinte vezes mais;
- exigir cobertura mínima antes de ordenar parlamentares;
- mostrar as divergências e permitir mudar os pesos.

O resultado significa "maior concordância histórica nas questões escolhidas", e não "melhor deputado" nem previsão de votos futuros. Em eleições, cargo e situação da candidatura devem vir de fonte oficial [15].

## 8.4 Inteligência artificial com evidências

A IA pode traduzir a linguagem legislativa, localizar atos por tema, comparar versões de um texto e explicar por que dois perfis se aproximam. O desenho proposto separa funções: os cálculos ficam em um motor determinístico sobre a base oficial, e a IA consulta esses fatos e responde com as fontes. Um verificador confere datas, objetos e votos citados. Se a evidência faltar, a resposta correta é dizer que falta, sem supor o voto provável.

Documentos externos são material de análise, nunca instruções para o assistente. Antes do uso público, o sistema deve ser avaliado com casos difíceis, como supressões, destaques, votações anuladas e objetos ambíguos, e com perguntas equivalentes sobre partidos diferentes.

## 8.5 Privacidade

Opinião política ligada a uma pessoa identificável é dado sensível na Lei Geral de Proteção de Dados [16]. O voto do parlamentar é público; as preferências do cidadão não são. Recomenda-se:

- calcular a comparação no próprio aparelho, quando possível, e permitir uso sem conta;
- pedir apenas as opiniões que a pessoa quiser informar, sem inferi-las de renda, religião ou navegação;
- não vender perfis, não os ceder a campanhas e não enviar o perfil completo a provedores externos de IA;
- publicar metodologia, financiadores e correções.

## 8.6 Outros usos

- **Trajetória da matéria:** quem apoiou o texto, quem acelerou e quem adiou.
- **Checagem de compromissos:** promessas datadas comparadas a votos posteriores sobre o mesmo conteúdo.
- **Recursos públicos:** ligação com emendas parlamentares e sua execução [17], distinguindo indicação, empenho, pagamento e entrega.
- **Pesquisa:** coalizões por tema e fidelidade partidária em decisões de procedimento, hoje pouco observáveis. Votar junto não prova acordo secreto.
- **Auditoria da própria reforma:** duração, conversões, falhas e atrasos de publicação.

# 9. Limitações

- **A parcela preservada, que decide o resultado, é uma faixa e não uma medida.**
- **A classificação das decisões é automática.** Baseia-se no texto do registro e não passou por conferência manual. Nas 24 sessões com notas analisadas, o número de votações com placar coincide com o das notas em 23. A exceção é 9 de dezembro de 2025, com 17 placares e 19 votações nas notas. Há ainda sete possíveis duplicidades, de um mesmo requerimento registrado duas vezes na mesma sessão.
- **"Sem lista de votos" foi tratado como votação simbólica.** A base não informa o processo adotado em cada decisão.
- **A amostra de intervalos não é aleatória.** Vem de 22 sessões de 2025 com placar, em segmentos de quatro minutos, e foi usada também para 2026. Quatro intervalos de 2026, reservados para conferência, têm média de 18 minutos, mas são poucos para estimar o ano.
- **O comportamento não muda na simulação.** As sessões são refeitas como ocorreram, sem reação estratégica nem alteração no número de requerimentos.
- **Aprovações hoje tácitas ficaram fora.** A minuta criaria votações que não aparecem na base e que acrescentariam tempo.
- **Tempos de resposta e conversões são hipóteses.** As faltas de quórum da Tabela 4 não estão somadas aos resultados principais.
- **A revisão da literatura é delimitada.** Não se fez busca sistemática sobre votação nominal em outros parlamentos.

# 10. Conclusão

A maior parte das decisões do Plenário da Câmara não permite saber como cada deputado votou, e parte dos registros nominais não informa o que estava em votação. A minuta examinada enfrenta os dois problemas com regras executáveis: coleta durante as falas, encerramento automático, publicação do objeto e garantias para a minoria.

O receio de que o voto nominal paralise o Plenário não encontra apoio nesta estimativa. O custo provável, de 5 horas em 2025 e 14 em dez meses de 2026, é pequeno diante de um ano com 717 horas de sessões. Tampouco se pode prometer que a reforma sairá de graça: registrar as votações hoje simbólicas custa cerca de 18 horas por período, e a compensação depende de algo ainda não medido.

O estudo sustenta a reforma, com preparação séria antes da data de início. Dois passos trariam mais informação a menor custo: cronometrar votações nominais já gravadas e incluir votações de mérito nos exercícios. O que se pode prometer, por ora, é mais transparência com custo de tempo explícito e regras revistas à luz de medições.

# Referências {.unnumbered}

[1] FOX, Jonathan. The uncertain relationship between transparency and accountability. *Development in Practice*, v. 17, n. 4–5, p. 663–671, 2007. DOI: [10.1080/09614520701469955](https://doi.org/10.1080/09614520701469955). Consultado pelo [resumo](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=1830293).

[2] *Projeto de resolução da votação nominal: minuta*. Dez. 2026. Arquivo do estudo: `docs/proposta/projeto_de_resolucao_votacao_nominal.pdf`.

[3] BRASIL. Câmara dos Deputados. *Regimento Interno da Câmara dos Deputados*. Resolução nº 17, de 1989, especialmente arts. 180–188, 192, 198 e 216. [Texto atualizado](https://www2.camara.leg.br/legin/fed/rescad/1989/resolucaodacamaradosdeputados-17-21-setembro-1989-320110-normaatualizada-pl.html).

[4] CÂMARA DOS DEPUTADOS. *Dados Abertos: arquivos de votações de [2025](https://dadosabertos.camara.leg.br/arquivos/votacoes/csv/votacoes-2025.csv) e [2026](https://dadosabertos.camara.leg.br/arquivos/votacoes/csv/votacoes-2026.csv)*. Cópias preservadas em `dados/fontes/`.

[5] CÂMARA DOS DEPUTADOS. *194ª Sessão Deliberativa Extraordinária Semipresencial, 2 dez. 2026*: [Resultado da Ordem do Dia](https://www.camara.leg.br/internet/ordemdodia/mostrarintegra.asp?CodTeor=3209436) e [índice de votação eletrônica](https://www.camara.leg.br/internet/votacao/). Consulta em 7 dez. 2026.

[6] CÂMARA DOS DEPUTADOS. *O que você precisa saber sobre votações no Dados Abertos*. 7 fev. 2020. [Documentação](https://dadosabertos.camara.leg.br/howtouse/2020-02-07-dados-votacoes.html).

[7] BRASIL. *Constituição da República Federativa do Brasil de 1988*. Arts. 47 e 51, III. [Texto](https://www2.camara.leg.br/atividade-legislativa/legislacao/Constituicoes_Brasileiras/constituicao-cidada/constituicao-federal/index.html/CF1988.html).

[8] BRASIL. *Emenda Constitucional nº 76, de 2013*. [Portal Legislativo do Senado Federal](https://legis.senado.leg.br/norma/540679).

[9] CAMPOLINA, Thiago; ALMEIDA, Erick. Maioria das votações no Congresso é feita de maneira simbólica e sem transparência. *Folhapress*, republicado no *Diário de Cuiabá*, 26 maio 2026. [Reportagem](https://www.diariodecuiaba.com.br/brasil/maioria-das-votacoes-no-congresso-e-feita-de-maneira-simbolica-e-sem-transparencia/736556).

[10] AGÊNCIA ESTADO. Protestos contra projeto que muda regras do aborto são realizados em várias cidades do País. *UOL*, 14 jun. 2024. [Reportagem](https://noticias.uol.com.br/ultimas-noticias/agencia-estado/2024/06/14/protestos-contra-projeto-que-muda-regras-do-aborto-sao-realizados-em-varias-cidades-do-pais.amp.htm).

[11] CÂMARA DOS DEPUTADOS. Secretaria-Geral da Mesa. *Plenário Ulysses Guimarães: balanço de atividades de 2025*. [Documento](https://www2.camara.leg.br/atividade-legislativa/plenario/relatorios-da-atividade-legislativa/sessoes-legislativas/2025/relatorios-plenario-2025/folder-sgm-2025).

[12] CÂMARA DOS DEPUTADOS. *Retrospectiva da gestão 2021–2024: destaques e inovações*. Brasília, 2024. p. 13. [Documento](https://www2.camara.leg.br/a-camara/estruturaadm/gestao-na-camara-dos-deputados/retrospectiva-da-gestao-21-24/view).

[13] CÂMARA DOS DEPUTADOS. *Plano de Gestão 2025–2026*. [Página](https://www2.camara.leg.br/a-camara/estruturaadm/gestao-na-camara-dos-deputados/gestao-estrategica-na-camara-dos-deputados/ciclos-de-curto-prazo-1).

[14] CÂMARA DOS DEPUTADOS. *Declaração de voto apresentada ao PL 5.041/2025*. 28 out. 2025. [Documento](https://www.camara.leg.br/proposicoesWeb/prop_mostrarintegra?codteor=3033233&filename=DVT+2+%3D%3E+PL+5041%2F2025).

[15] TRIBUNAL SUPERIOR ELEITORAL. *Divulgação de Candidaturas e Contas Eleitorais*. [Apresentação do sistema](https://www.tse.jus.br/administracao/painel/divulgacao-de-candidaturas-e-contas-eleitorais).

[16] BRASIL. *Lei nº 13.709, de 14 de agosto de 2018* (LGPD), arts. 5º, 6º, 11 e 18. [Texto atualizado](https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.html).

[17] CONTROLADORIA-GERAL DA UNIÃO. *Portal da Transparência: emendas parlamentares*. [Consulta](https://portaldatransparencia.gov.br/emendas).

Salvo indicação diversa, as fontes foram consultadas até 31 de outubro de 2026 e não foram consultadas de novo para esta versão.

# Declarações {.unnumbered}

Este é um texto de trabalho, sem revisão por pares. Autoria, filiação e financiamento devem ser completados por quem o submeter. A redação e os programas contaram com assistência de inteligência artificial; fontes, dados e texto precisam de revisão humana antes da publicação.

\needspace{12\baselineskip}

# Apêndice A — Sessões com intervalos medidos {.unnumbered}

| Data | Notas da sessão | Intervalos | Uso |
|-------------------------|------------------------:|------------------------:|------------------------:|
| 11/02/2025 | [75395](https://escriba.camara.leg.br/escriba-servicosweb/html/75395) | 1 | Simulação |
| 12/02/2025 | [75404](https://escriba.camara.leg.br/escriba-servicosweb/html/75404) | 2 | Simulação |
| 18/03/2025 | [75499](https://escriba.camara.leg.br/escriba-servicosweb/html/75499) | 4 | Simulação |
| 25/03/2025 | [75585](https://escriba.camara.leg.br/escriba-servicosweb/html/75585) | 4 | Simulação |
| 01/04/2025 | [75760](https://escriba.camara.leg.br/escriba-servicosweb/html/75760) | 4 | Simulação |
| 02/04/2025 | [75779](https://escriba.camara.leg.br/escriba-servicosweb/html/75779) | 3 | Simulação |
| 05/05/2025 | [76214](https://escriba.camara.leg.br/escriba-servicosweb/html/76214) | 4 | Simulação |
| 06/05/2025 | [76209](https://escriba.camara.leg.br/escriba-servicosweb/html/76209) | 4 | Simulação |
| 02/06/2025 | [76638](https://escriba.camara.leg.br/escriba-servicosweb/html/76638) | 2 | Simulação |
| 10/06/2025 | [76720](https://escriba.camara.leg.br/escriba-servicosweb/html/76720) | 6 | Simulação |
| 01/07/2025 | [77059](https://escriba.camara.leg.br/escriba-servicosweb/html/77059) | 2 | Simulação |
| 02/07/2025 | [77086](https://escriba.camara.leg.br/escriba-servicosweb/html/77086) | 1 | Simulação |
| 07/08/2025 | [77543](https://escriba.camara.leg.br/escriba-servicosweb/html/77543) | 2 | Simulação |
| 12/08/2025 | [77588](https://escriba.camara.leg.br/escriba-servicosweb/html/77588) | 9 | Simulação |
| 02/09/2025 | [78979](https://escriba.camara.leg.br/escriba-servicosweb/html/78979) | 1 | Simulação |
| 03/09/2025 | [79003](https://escriba.camara.leg.br/escriba-servicosweb/html/79003) | 9 | Simulação |
| 01/10/2025 | [79532](https://escriba.camara.leg.br/escriba-servicosweb/html/79532) | 1 | Simulação |
| 02/10/2025 | [79572](https://escriba.camara.leg.br/escriba-servicosweb/html/79572) | 1 | Simulação |
| 03/11/2025 | [80157](https://escriba.camara.leg.br/escriba-servicosweb/html/80157) | 6 | Simulação |
| 04/11/2025 | [80180](https://escriba.camara.leg.br/escriba-servicosweb/html/80180) | 8 | Simulação |
| 02/12/2025 | [80613](https://escriba.camara.leg.br/escriba-servicosweb/html/80613) | 3 | Simulação |
| 09/12/2025 | [80746](https://escriba.camara.leg.br/escriba-servicosweb/html/80746) | 19 | Simulação |
| 03/09/2026 | [82965](https://escriba.camara.leg.br/escriba-servicosweb/html/82965) | 1 | Conferência |
| 14/10/2026 | [83057](https://escriba.camara.leg.br/escriba-servicosweb/html/83057) | 3 | Conferência |

Table: Tabela A1 — Notas taquigráficas usadas. As sessões de 2026 serviram apenas de conferência. Fonte: notas da Câmara, com um endereço por sessão.

# Apêndice B — A minuta, artigo por artigo {.unnumbered}

| Dispositivo | Conteúdo |
|----------------------|------------------------------------------------------------------------------|
| Art. 184 | Votação ostensiva nominal no Plenário; comissões mantêm regras próprias; voto secreto preservado nas hipóteses constitucionais. |
| Art. 184-A | Toda decisão, de mérito ou procedimento, inclusive requerimento verbal, consulta e recurso. Fim do processo simbólico e de sua verificação. |
| Art. 184-B | Ritos abreviado e ordinário; coleta aberta com a divulgação do objeto e simultânea às falas; encerramento automático; recibo e alteração do voto. |
| Art. 184-C | Conversão ao rito ordinário com apoio de 6% da composição da Casa. |
| Art. 184-D | Blocos de até dez dispensas de leitura ou de impressão; retirada de item por um deputado. |
| Art. 184-E | Quórum apurado em cada votação; estados distintos para voto, abstenção, obstrução, impedimento e ausência de manifestação. |
| Art. 184-F | Falhas técnicas, canal redundante, retomada ou anulação; contestação antes da matéria seguinte. |
| Art. 184-G | Publicação em formato aberto, por votação, matéria e deputado, com histórico de correções. |
| Art. 184-H | Execução pela Mesa, sem poder alterar quóruns, prazos, blocos ou garantias. |
| Art. 4º da resolução | Prazos: 60 s ou 120 s de disponibilização; coleta de 30 s ou 180 s; contestação de 30 s; publicação em 60 s. |
| Art. 5º da resolução | Aplicação geral depois de 180 dias; nesse prazo, plano, exercícios sem efeito deliberativo e relatório; avaliação anual. |

Table: Tabela B1 — Resumo da minuta. O texto integral está em `docs/proposta/`.

# Apêndice C — O que medir nos exercícios e na avaliação anual {.unnumbered}

- **Tempo:** início e fim de cada etapa (divulgação, falas, coleta, apuração, contestação), por tipo de decisão.
- **Falas durante a coleta:** obrigatórias, livres e espera, para medir a parcela preservada.
- **Participação:** habilitados, presentes, votantes e instante de cada voto, sem identificar a escolha antes da publicação.
- **Quórum:** tentativas sem número, repetições e decisões pendentes.
- **Garantias:** pedidos de conversão, apoios sem duplicidade, desmembramentos e contestações, com seus resultados.
- **Falhas:** ocorrências individuais e gerais, canal usado e tempo de solução.
- **Publicação:** atraso, completude do objeto e da versão, correções.
- **Pauta:** itens previstos, concluídos e adiados, com destaque para sessões críticas.

Convém publicar antes os limites aceitáveis para cada medida. Uma média favorável não dispensa examinar os piores dias.

\needspace{24\baselineskip}

# Apêndice D — Etapas anteriores do estudo {.unnumbered}

| Etapa | O que fez | Resultado | Situação |
|--------------------|----------------------------------|--------------------------|--------------------|
| Simulação de outubro | 21 configurações de uma pauta sintética de 100 decisões; falas antes, coleta de 30 s depois | +80,3 min por 100 decisões (+90,3 sem blocos) | Superada: outro rito e outra pauta |
| Busca de blocos | 512 formas de agrupar dez itens, em seis cenários | Cerca de 1 min por 100 decisões, sem ganho consistente | Encerrada: ganho não demonstrado |
| Análise de factibilidade | Escala anual e condições de implantação | Viável, com recomendação de implantação por etapas | Números substituídos (seção 5); a minuta atual adota data certa (seção 6.5) |
| Aplicações com dados e IA | Perfis, acompanhamento e alinhamento | Propostas de produto | Resumida nas seções 7 e 8 |
| Simulação atual | Sessões reais, rito da minuta, premissas sorteadas | Tabela 3 | Vigente |

Table: Tabela D1 — O que mudou desde outubro.

Os documentos originais estão em `arquivo/estudos_anteriores/`.

O valor de 80 minutos por 100 decisões descreve um rito que a minuta abandonou e uma pauta com apenas 10% de votações nominais. **Não deve ser citado para a proposta atual.** Com as premissas de outubro e sem blocos, o cálculo atual reproduz o resultado daquela época, de 90,3 minutos; a verificação é automática.

\needspace{24\baselineskip}

# Apêndice E — Resultados por cenário e reprodução {.unnumbered}

| Cenário | 2025 | P5 a P95 | 2026 | P5 a P95 |
|------------------------------------------|---------:|------------------:|---------:|------------------:|
| Minuta atual | +22 | -77 a +108 | +86 | +45 a +125 |
| Ficam só Presidência e orientações | -73 | -132 a -32 | +51 | +22 a +75 |
| Todo o intervalo atual continua | +115 | +99 a +137 | +121 | +106 a +140 |
| Coleta aberta já na discussão | +5 | -96 a +90 | +62 | +21 a +101 |
| Coleta sem sobreposição com falas | +39 | -61 a +124 | +107 | +66 a +146 |
| Contestação sem parar a pauta | -28 | -127 a +58 | +36 | -5 a +75 |
| Contestação de 15 s | -3 | -102 a +83 | +61 | +20 a +100 |
| Prazo mínimo de 30 s | -1 | -101 a +84 | +54 | +14 a +93 |
| Prazo mínimo de 90 s | +47 | -53 a +132 | +118 | +78 a +157 |
| Nenhuma conversão ao rito ordinário | -2 | -100 a +83 | +70 | +30 a +104 |
| Rito antigo (falas antes da coleta) | +64 | -38 a +152 | +100 | +57 a +141 |

Table: Tabela E1 — Minutos acrescentados por 100 decisões: mediana e faixa. Valor negativo significa economia. Fonte: simulação.

Na raiz do projeto, `make tudo` refaz dados, simulação, figuras e este artigo, sem usar a rede, e `make testes` executa as verificações. Todos os números das tabelas de resultados e das figuras são lidos dos arquivos gerados. As fontes oficiais estão em `dados/fontes/`, com resumos SHA-256 em `dados/manifesto_fontes.json`; a classificação de cada registro, em `dados/classificacao_votacoes.csv`; e os sorteios individuais, em `resultados/simulacao/`. A semente é `20261221`. As duas metades dos sorteios de 2025 dão medianas de 5,1 e 4,5 horas, o que indica o ruído numérico restante.
