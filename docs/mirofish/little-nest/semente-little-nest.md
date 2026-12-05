# Little Nest: documento-semente para simulação no MiroFish

> Material de entrada para uma simulação com vários agentes de IA. Descreve o app Little Nest, o mercado
> de apps de acompanhamento do sono e da rotina do bebê no Brasil e quem participa da decisão de usar e
> pagar. Os personagens da seção 6 são **arquétipos fictícios**. As afirmações sobre o mercado são
> **hipóteses de trabalho**, não dados medidos.

---

## 1. O que é o Little Nest

O Little Nest é um app (web, instalável no celular como aplicativo) para a família acompanhar e
organizar a rotina do bebê: sono, alimentação, remédios, atividades e recados entre quem cuida.
A frase que guia o produto é: **"O bebê é cuidado como os pais planejaram."**

A ideia central é que o bebê raramente é cuidado só pelos pais. Babá, avós, berçário e consultora do
sono participam da rotina, e a informação se perde entre eles: no WhatsApp, em caderninho, de boca.
O Little Nest junta todo mundo no mesmo registro, com permissões diferentes para cada papel.

O app está em português, foi pensado para o Brasil e é usado hoje por uma família real (a família da
bebê Isabela), que serviu de base para o desenvolvimento.

## 2. O que o app faz hoje

### Para quem registra no dia a dia (babá, pai, mãe)
- **Registro rápido com uma mão**: sono (início e fim), despertar noturno (e se "voltou a dormir"),
  mamada, refeição (com aceitação e alimentos oferecidos pela primeira vez), banho, atividade, remédio,
  fralda e anotação. Tem "Desfazer" por 15 segundos e correção posterior pelos pais.
- **Tela "Hoje"**: resumo do dia, "há quanto tempo" o bebê acordou ou dormiu, recado dos pais para a
  babá, clima, atalhos e a rotina do dia.
- **Régua do dia de 24 h** com a previsão da próxima soneca em tracejado.
- **Quarto Escuro**: modo de tela com luz âmbar, para registrar de madrugada sem acender a luz.
- **Modo Babá**: prioriza recado, sono, refeições e despertares; a babá não vê as áreas administrativas.

### Para os pais
- **Plano de sono dinâmico**: o app calcula a rotina do dia (horário provável de sonecas e da noite)
  a partir do despertar real do bebê e do plano definido. O plano tem **versões** (por exemplo, "plano
  da consultora v2"), e cada dia usa a versão que valia naquele dia.
- **Resumo da semana e do mês**: sono diurno e noturno, despertares por noite, % de eventos dentro do
  plano, aceitação das refeições, alimentos novos, atividades, remédios. Frases automáticas "Em poucas
  palavras" (só fatos, sem conselhos médicos).
- **Lembretes de remédio** em horário fixo e notificações no celular.
- **Listas e cardápio**: alimentos, categorias, atividades, remédios com foto, cardápio da semana,
  ideias de brincadeiras por idade e dicas de textura de alimentos.
- **Permissões por papel**: pai, mãe, babá, autorizado (ex.: avó), consultora. Os pais convidam e
  revogam acesso.

### Para profissionais
- **Link do pediatra**: os pais geram um link temporário (24 h, 48 h ou 7 dias) com o resumo dos últimos
  7, 14 ou 30 dias. O pediatra vê só o resumo, sem login, e pode imprimir em PDF. Os pais podem revogar.
- **Consultora do sono**: tem conta própria, acompanha várias famílias (carteira), lê todos os registros
  da família que a convidou, prepara rascunhos de plano e publica nova versão do plano de sono. Os pais
  são avisados quando ela publica. Há troca de mensagens entre pais e consultora, e orientações que
  também aparecem para a babá.

### O que ainda não existe
- Não está nas lojas de aplicativo (App Store / Google Play); instala-se pelo navegador.
- Não há preço nem plano pago definido.
- Não há sensor, câmera ou integração com babá eletrônica: tudo é registro manual.
- Módulo da casa (estoque, limpeza, funcionárias) existe mas está pausado.

## 3. Problemas que o Little Nest diz resolver (hipóteses)

- **Informação espalhada entre cuidadores.** A babá manda áudio no WhatsApp, a avó esquece de anotar a
  mamada, os pais chegam à noite sem saber quanto o bebê dormiu.
- **Pais exaustos não conseguem seguir um plano de sono** sem saber, em tempo real, quando é a próxima
  janela de sono.
- **A consultora do sono trabalha às cegas.** Hoje ela recebe planilhas, fotos de caderno e mensagens
  desorganizadas, e gasta tempo montando o histórico de cada família.
- **Consultas com o pediatra são curtas** e os pais respondem "dormiu mais ou menos" sem dados.
- **Registrar de madrugada é difícil**: tela clara, duas mãos ocupadas, cansaço.

## 4. O mercado (hipóteses a testar)

- Já existem apps estrangeiros populares de acompanhamento do bebê, muitos em inglês, com assinatura
  mensal ou anual e recursos de previsão de sono. Também há apps gratuitos com anúncios e apps de
  marcas de fraldas e fórmulas.
- No Brasil, a **consultoria do sono infantil** é um mercado em crescimento, muito ativo no Instagram.
  As consultoras vendem pacotes de acompanhamento de algumas semanas e costumam usar WhatsApp,
  planilhas e formulários próprios.
- A **babá ou berçário** é comum nas famílias de classe média e alta, o que torna o registro
  compartilhado uma dor real.
- Muitos pais desistem de apps de registro depois das primeiras semanas, quando o cansaço diminui ou a
  rotina se estabiliza.
- **Dados de crianças são sensíveis** (LGPD exige consentimento específico dos pais). Confiança e
  privacidade pesam na decisão.

## 5. Quem participa da decisão

- **Mãe e pai** de bebês de 0 a 2 anos: decidem usar e pagar. Valorizam simplicidade, sono do bebê e
  tranquilidade quando estão longe.
- **Babá**: é quem mais registra. Se o app der trabalho, ela não usa, e o app morre.
- **Avós e outros cuidadores**: usam pouco, têm menos familiaridade com tecnologia.
- **Consultora do sono**: pode indicar o app para todas as famílias que atende, ou exigir que usem.
- **Pediatra**: pode valorizar os dados ou desconfiar de "pais que medem demais".
- **Berçários e escolas de educação infantil**: já usam agendas digitais próprias.
- **Concorrentes**: apps estrangeiros de rastreamento do bebê, apps gratuitos, planilhas e o próprio
  WhatsApp.

## 6. Arquétipos fictícios para a simulação

- **Juliana, 34, mãe de primeira viagem (São Paulo), gerente em empresa de tecnologia.** Voltou ao
  trabalho quando a filha fez 5 meses. Tem babá. Ansiosa com o sono; já testou dois apps em inglês e
  abandonou. Pagaria por algo que funcione, mas odeia app complicado.
- **Rodrigo, 37, pai (Curitiba).** Gosta de dados e gráficos. Faz o turno da madrugada. Quer saber se
  o plano de sono está funcionando "em números".
- **Dona Célia, 58, babá há 20 anos.** Celular simples, letra grande. Prefere mandar áudio no WhatsApp.
  Se sentir que está sendo vigiada, resiste.
- **Patrícia, 41, consultora do sono infantil (Belo Horizonte).** Atende 15 famílias por mês, tem 40 mil
  seguidores no Instagram. Hoje usa planilha e WhatsApp. Quer ferramenta profissional, mas tem medo de
  depender de um app pequeno e de as famílias não registrarem.
- **Dr. Marcelo, 50, pediatra.** Consultas de 20 minutos. Acha útil ver dados, mas não quer mais uma
  plataforma para entrar nem "mãe trazendo planilha de 30 páginas".
- **Aline, 29, mãe (Recife), orçamento apertado.** Não tem babá; a avó ajuda. Usa só apps gratuitos.
  Questiona pagar por algo que "o caderninho resolve".
- **Fernanda, 36, mãe de gêmeos (Rio de Janeiro).** Caos total. Precisa registrar dois bebês e tem duas
  babás em turnos.
- **Lucas, 33, pai que trabalha fora.** Quer acompanhar o dia do filho pelo celular durante o trabalho.
- **Coordenadora de berçário particular.** Já usa agenda digital da escola e não quer mais uma.

## 7. Tensões e perguntas abertas

1. **Quem paga?** Os pais (assinatura), a consultora (ferramenta profissional que ela inclui no pacote)
   ou um modelo gratuito com plano pago?
2. **Babá como usuária principal.** O registro feito pela babá é visto como ajuda ou como vigilância?
   O app consegue ser simples o suficiente para quem não gosta de tecnologia?
3. **Consultora do sono como canal de venda.** As consultoras adotariam e indicariam o app? O que elas
   precisam para trocar a planilha?
4. **Link do pediatra.** Médicos valorizam ou ignoram? Isso ajuda a convencer os pais?
5. **Abandono.** O que faz as famílias continuarem usando depois dos primeiros meses?
6. **Concorrência estrangeira.** Ser brasileiro, em português e pensado para babá e consultora é
   suficiente para competir com apps maiores?
7. **Privacidade.** Pais confiam em colocar dados do filho num app novo? Que garantias querem?
8. **Escopo.** Os recursos além do sono (cardápio, brincadeiras, remédios, casa) ajudam ou confundem?

## 8. O que se quer prever

Como mães, pais, babás, avós, consultoras do sono e pediatras reagem ao Little Nest quando ele é
lançado no Brasil. Interessa saber:

- quem adota primeiro e quem resiste;
- se a babá usa ou boicota;
- quais recursos geram mais interesse espontâneo (plano de sono dinâmico, modo babá, Quarto Escuro,
  link do pediatra, consultora, resumos);
- quanto e como as pessoas aceitariam pagar, e quem deveria pagar;
- se as consultoras do sono virariam canal de distribuição;
- principais motivos de abandono e de recomendação;
- o que mudar no produto, no preço ou na comunicação antes de lançar.
