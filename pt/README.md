[Início do repositório](../README.md) · [English](../en/README.md)

**Outros formatos:** [PDF](academia-dos-contraexemplos.pdf) · [HTML](academia-dos-contraexemplos.html) · [Markdown](academia-dos-contraexemplos.md) · [LaTeX](academia-dos-contraexemplos.tex)

---

# A Academia dos Contraexemplos

*ou Da impossibilidade de aprovar um pull request*

Um diálogo filosófico apócrifo · Atenas · Python 3 · Edição satírica, revista e ainda não aprovada

> “Não entre aqui quem não tiver um ambiente Python com aritmética exata e um arquivo `.tex` compilando sem warnings.”
>
> — Inscrição à entrada da Academia

---

## Sumário

- Personagens do diálogo
- **Canto I** — A alegoria do assert
- **Canto II** — O número que não cabe no mundo
- **Canto III** — O ser, o devir e o CI/CD
- **Canto IV** — A caverna dos graus de liberdade
- **Canto V** — O equilíbrio daquilo que ninguém vê
- **Canto VI** — Alexandre e a dimensão do servidor
- **Canto VII** — A teoria que não passou no review
- **Canto VIII** — Ata da reunião extraordinária
- Nota de encerramento

---

## Personagens do diálogo

- **Sócrates**, revisor. Tem perguntas.
- **Platão**, autor. Tem uma ideia.
- **Aristóteles**, mantenedor. Tem um notebook.
- **Diógenes**, morador de um barril. Tem um contraexemplo.
- **Pitágoras**, para quem tudo é número.
- **Demócrito**, para quem tudo são bits e vazio.
- **Protágoras**, para quem tudo depende.
- **Heráclito**, para quem tudo muda.
- **Parmênides**, para quem nada muda.
- **Zenão**, para quem nada termina.
- **Epicuro**, para quem já é hora do jantar.
- **Alexandre, o Grande**, patrocinador. Tem créditos.

*Cena: a Academia, em Atenas. Época: não fixada.*

---

## Canto I — A alegoria do assert

*Reuniram-se na Academia filósofos de épocas incompatíveis. Ninguém consultou o calendário: Zenão ainda calculava quanto faltava para a reunião começar. Aristóteles abriu o notebook.*

**Aristóteles** — Senhores, eis a primeira demonstração computacional da verdade. O resíduo é 10⁻¹⁶. Todos os testes passaram.

**Sócrates** — Dizes que o teste passou porque o resíduo foi 10⁻¹⁶. Mas dize-me, nobre programador: o que é um zero para uma máquina de precisão finita? Acaso confundes a ausência de erro no teu `assert` com a presença da verdade no sistema? E se houver um grau de liberdade oculto rindo da tua cobertura de código?

**Aristóteles** — Temos 100% de cobertura.

**Diógenes** — E eu tenho 100% de cobertura do meu barril, onde moro dentro de um terminal SSH. Isso não demonstra a inexistência de Atenas.

**Platão** — Talvez exista um zero perfeito, do qual os zeros computacionais sejam apenas sombras projetadas na caverna.

**Demócrito** — O zero é uma sequência de bits.

**Platão** — Mas o teu zero e o meu podem ter representações diferentes. Há até um zero negativo — igual ao positivo, garante o padrão, exceto quando não é.

**Demócrito** — Então são dois zeros.

**Sócrates** — E quantos zeros são necessários para que não haja nenhum?

**Aristóteles** — Pelo amor dos deuses, importem o SymPy.

**Diógenes** — Antes de importar qualquer coisa, tenho uma pergunta. Que propriedade o teu teste realmente verifica?

**Aristóteles** — Verifica se o resultado está próximo do esperado.

**Sócrates** — E quem verificou se o esperado está próximo da verdade?

*Aristóteles abriu uma issue. Sócrates solicitou mais informações. A primeira reunião terminou sem que ninguém conseguisse declarar o valor de zero.*

---

## Canto II — O número que não cabe no mundo

*Pitágoras, que até então mantinha a dignidade de quem descobrira a harmonia do universo, apresentou a sua biblioteca de aritmética racional.*

**Pitágoras** — Tudo é número. Eis a representação perfeita: `Fraction`. Nenhuma aproximação, nenhum erro.

**Diógenes** — Calcula a diagonal deste quadrado de lado um.

**Pitágoras** — A raiz de dois.

**Diógenes** — Agora guarda isso na tua classe.

*Pitágoras digitou. O terminal respondeu sem pestanejar:*

```
>>> Fraction(2 ** 0.5)
Fraction(6369051672525773, 4503599627370496)
```

*Quase a raiz de dois. O silêncio que se seguiu foi considerado a primeira crise existencial registrada em um terminal.*

**Pitágoras** — Mas eu posso aumentar o denominador!

**Sócrates** — Podes. E em qual denominador a raiz de dois se torna racional?

**Pitágoras** — Hipaso fez-me essa mesma pergunta. Fechamos a issue no mar.

**Protágoras** — Depende do épsilon. O homem é a medida de todas as coisas. Cada desenvolvedor deveria escolher a sua própria tolerância.

**Pitágoras** — Mas o quadrado da aproximação não será exatamente dois. Sobra um resíduo de 10⁻¹⁶.

**Protágoras** — No meu ambiente funciona.

*Aristóteles, cujos testes também teriam passado, fechou discretamente o notebook.*

**Platão** — A raiz de dois existe perfeitamente no mundo das formas. O problema é o teu recipiente.

**Aristóteles** — Podemos representá-la simbolicamente, como `sqrt(2)`. Não precisamos que ela seja uma fração.

**Demócrito** — E essa expressão também é armazenada em bits. Portanto, eu estava certo.

**Sócrates** — Armazenaste a raiz ou instruções para operar com ela?

**Diógenes** — E quando pedirem um decimal com infinitas casas, vais entregar o computador inteiro?

**Pitágoras** — Então o número existe, a representação existe, mas a realização exata nesta classe não existe.

**Aristóteles** — Finalmente, uma distinção útil. Escreve isso como teorema.

**Protágoras** — Eu preferia resolver alterando a tolerância.

**Diógenes** — Apaguei o teu ambiente. Agora funciona em lugar nenhum — enfim, um resultado reprodutível.

---

## Canto III — O ser, o devir e o CI/CD

*Zenão recebeu a tarefa de publicar a biblioteca. O painel de integração contínua marcava 87,5% desde a manhã anterior.*

**Zenão** — Para chegar ao fim, o pipeline precisa antes percorrer metade do que falta. Depois, metade do que ainda falta. E assim por diante.

**Aristóteles** — A soma converge para um. A série geométrica tem limite.

**Zenão** — O serviço de CI cobra por etapa, não por limite.

**Heráclito** — Não há problema. Ninguém executa duas vezes o mesmo script, pois nem os ponteiros de memória nem o estado do kernel são os mesmos.

**Parmênides** — A mudança é ilusão. O meu repositório contém apenas `Initial commit`.

**Heráclito** — Mostra o hash.

**Parmênides** — Imutável.

**Heráclito** — E as dependências?

**Parmênides** — …

**Sócrates** — Se duas execuções possuem estados internos diferentes, mas produzem exatamente a mesma observação, em que sentido são distintas para nós?

**Demócrito** — Nos bits internos, evidentemente.

**Protágoras** — Não me importam os bits que não aparecem na interface.

**Diógenes** — Até um deles guardar a tua senha em texto puro.

**Heráclito** — Então nem toda mudança é observável. Fecharei a issue como `wontfix`.

**Platão** — Talvez a igualdade dos resultados seja a forma ideal comum às duas execuções.

**Aristóteles** — Chama-se equivalência relativa ao protocolo de teste. Não precisamos abrir outro departamento de metafísica.

**Parmênides** — Concordo com a equivalência. Discordo da existência de duas execuções.

**Epicuro** — São seis da tarde. O verdadeiro prazer — a ataraxia — consiste em não manter pipelines que precisem de supervisão aos domingos.

*Zenão atualizou a página: 93,75%. Epicuro foi embora. O pipeline continuou convergindo; a fatura, divergindo.*

---

## Canto IV — A caverna dos graus de liberdade

*Aristóteles colocou diante dos demais uma caixa-preta com dois estados internos, x e y. O instrumento devolvia apenas x. Anunciou que havia reconstruído o sistema.*

**Sócrates** — Reconstruíste x ou a caixa?

**Aristóteles** — Conheço perfeitamente todas as respostas do instrumento.

**Diógenes** — Então olha isto. Uma caixa contém (1, 0); a outra, (1, 999). O teu instrumento responde “um” em ambas.

**Platão** — Tal como na caverna: sombras idênticas, objetos distintos.

**Protágoras** — Para mim, são a mesma caixa.

**Demócrito** — Para mim, são caixas diferentes. A segunda tem outros bits.

**Sócrates** — E se a pergunta for quanto vale x?

**Protágoras** — Um.

**Sócrates** — E se a pergunta for quanto vale y?

**Protágoras** — Não sei.

*Sócrates registrou a primeira resposta correta da reunião.*

**Aristóteles** — Portanto, o experimento é suficiente para uma propriedade e insuficiente para outra. Não é preciso conhecer a caixa inteira para responder à primeira pergunta.

**Pitágoras** — Posso acrescentar uma segunda leitura: x + y. Assim recuperaremos y por subtração exata. Subtrair, eu ainda sei.

**Zenão** — Mas quantas sondas são necessárias?

**Diógenes** — Duas leituras neste protocolo; se só queremos y e podemos medi-lo diretamente, basta uma. Não inventes infinitos passos para justificar o teu pipeline.

**Heráclito** — E se y mudar entre as leituras?

**Aristóteles** — Então a preparação precisa garantir que as leituras sejam comparáveis, ou devemos incorporar a dinâmica.

**Platão** — A caverna está ficando bastante complicada.

**Sócrates** — Não foi a caverna que se complicou. Foi a nossa pergunta.

*Diógenes abriu um pull request de uma linha no `README`: “Cobertura completa do que decidimos observar não é cobertura completa do que existe.” Na revisão, Sócrates pediu a definição de “existe”.*

---

## Canto V — O equilíbrio daquilo que ninguém vê

*Para recuperar o prestígio, Aristóteles trouxe dois sistemas de Langevin. Garantiu que ambos estavam em equilíbrio, pois apresentavam a mesma resposta e as mesmas flutuações observadas.*

**Diógenes** — Mesma resposta em todos os tempos?

**Aristóteles** — Sim.

**Diógenes** — Mesma covariância?

**Aristóteles** — Sim.

**Diógenes** — Então, sob as condições adequadas, posso manter exatamente essas observações e construir um sistema que dissipa arbitrariamente mais energia.

*Epicuro, que voltara apenas para buscar o carregador, deteve-se à porta.*

**Epicuro** — Arbitrariamente mais? Quem paga a conta de luz?

**Parmênides** — Se as observações não mudam, não houve mudança.

**Heráclito** — Isso é confundir o rio com a fotografia do rio.

**Sócrates** — Pode haver desequilíbrio sem que a tua definição experimental o reconheça?

**Aristóteles** — Sim, mas isso depende da geometria. Se o posto r atingir n − m, nessa classe a dissipação compatível com os dados de equilíbrio é zero. Caso contrário, pode não existir cota superior finita.

**Pitágoras** — Um posto deficiente e a conclusão salta de zero para infinito?

**Aristóteles** — Exatamente. Não se trata de trocar 10⁻¹⁶ por uma tolerância mais generosa.

**Protágoras** — Eu estava prestes a sugerir isso.

**Platão** — A sombra não determina o fogo.

**Demócrito** — Então abramos a caixa e olhemos os graus de liberdade ocultos.

**Diógenes** — Ou mudemos o confinamento e registremos as covariâncias transientes de dois tempos. Não precisamos abrir a caixa se o experimento certo consegue resolver a ambiguidade.

**Sócrates** — E qual é a diferença entre provar que o sistema está em equilíbrio e provar que a tua observação não o contradiz?

*Aristóteles retirou do painel a palavra “certificado” e escreveu no lugar “não contradito”. Epicuro solicitou o cancelamento da assinatura de nuvem.*

---

## Canto VI — Alexandre e a dimensão do servidor

*Alexandre, o Grande, visitou a Academia oferecendo créditos ilimitados de AWS. Pitágoras, que ainda tentava converter √2 em fração, correu para recebê-lo.*

**Alexandre** — Pede-me o que quiseres.

**Diógenes** — Sai da frente do meu monitor.

**Pitágoras** — Com capacidade suficiente, resolveremos todas as obstruções.

**Sócrates** — Inclusive a irracionalidade?

**Pitágoras** — Bem… teremos mais capacidade.

**Platão** — Pode haver uma geometria que exija determinada dimensão para ser realizada. Não é a mesma dificuldade da fração.

**Aristóteles** — Exato. Duas medições podem ter a mesma métrica de Fisher no centro e exigir dimensões diferentes para preservar a métrica globalmente. A restrição muda a natureza do problema.

**Demócrito** — Então acrescentarei bits.

**Diógenes** — E se uma realização saturada só existir em dimensões múltiplas de três? O teu servidor de quatro não serve só porque é maior que o de três.

**Protágoras** — Mas posso aceitar uma aproximação.

**Pitágoras** — E nesse caso teremos um novo problema, com uma condição diferente. Não uma solução exata do anterior.

**Zenão** — E se existir solução, mas decidir se ela existe for fortemente NP-completo?

**Aristóteles** — Isso não demonstra que toda instância é impossível. Significa que há outra obstrução, agora de complexidade.

**Sócrates** — Portanto, existir, representar, identificar e encontrar são coisas diferentes.

**Alexandre** — Em Górdio, resolvi um problema desses com a espada.

**Sócrates** — Desataste o nó ou trocaste de problema?

**Alexandre** — Mas eu ofereci créditos ilimitados.

**Epicuro** — Os créditos são ilimitados. O tempo que desejo passar configurando IAM não é.

*Alexandre saiu convencido de que conquistar a Pérsia havia sido mais simples do que administrar permissões de acesso à Academia.*

---

## Canto VII — A teoria que não passou no review

*Após sete horas de discussão, Platão submeteu o manuscrito “Teoria de Tudo o Que Não Podemos Fazer”. O PDF tinha vinte e três páginas e um warning de referência indefinida.*

**Platão** — Proponho que toda obstrução decorra de uma única forma ideal.

**Aristóteles** — Demonstra.

**Platão** — A ideia é elegante.

**Diógenes** — Trouxe um contraexemplo.

*E pôs sobre a mesa um frango depenado. Platão reconheceu o frango.*

**Sócrates** — Antes de unificar as obstruções, sabemos sequer o que todas têm em comum?

**Pitágoras** — A minha é aritmética. Não se resolve aumentando o denominador até o fim.

**Zenão** — A minha envolve o fim. Preciso saber se o procedimento termina, não apenas se possui um limite.

**Heráclito** — A minha envolve aquilo que muda sem que a observação mude.

**Parmênides** — Continuo sem autorizar mudanças no manuscrito.

**Protágoras** — A minha depende da tolerância.

**Demócrito** — A minha envolve os recursos de representação.

**Epicuro** — A minha envolve o fato de que vocês ainda estão trabalhando às onze da noite — e de que alguém ficou com o meu carregador.

**Aristóteles** — Podemos classificar essas dificuldades sem presumir que sejam equivalentes. Depois, procurar teoremas que realmente as relacionem.

**Sócrates** — E uma pergunta bem formulada garante que exista uma resposta?

**Diógenes** — Não. Mas garante que Platão vai escrever um livro.

**Platão** — Já comecei o segundo.

**Sócrates** — Aprovarei o pull request quando soubermos o que estamos afirmando, quais são as hipóteses e o que constituiria um contraexemplo.

**Diógenes** — Já fiz o merge na `main`.

*Sócrates solicitou uma revisão. Parmênides contestou a existência do merge. Heráclito informou que o repositório já era outro. O PDF continuou com um warning.*

---

## Canto VIII — Ata da reunião extraordinária

*Registro lavrado por Aristóteles, com objeções de todos os presentes. As decisões abaixo foram aprovadas por maioria, exceto a existência da maioria, contestada por Sócrates.*

**Deliberação I** — Um teste aprovado não demonstra mais do que aquilo que seu contrato permite concluir.

**Deliberação II** — Uma aproximação excelente não deve ser promovida a igualdade exata por aclamação popular.

**Deliberação III** — A ausência de diferenças observadas não prova a ausência de diferenças no sistema.

**Deliberação IV** — A formulação de uma pergunta não obriga a natureza a fornecer uma resposta do tipo exigido.

**Deliberação V** — Uma teoria pode deixar perguntas abertas. Não pode apagar seus contraexemplos para fechar o manuscrito.

**Deliberação VI** — É vedado transformar uma descoberta lateral em objetivo central sem registro em ata.

**Epicuro** — Proponho ainda que nenhuma reunião científica ultrapasse o horário de jantar.

**Zenão** — Aprovado, desde que possamos chegar a esse horário.

**Parmênides** — Oponho-me à atualização da ata.

**Heráclito** — Já está desatualizada.

**Protágoras** — Depende da versão.

**Demócrito** — Depende dos bits.

**Pitágoras** — Depende da aritmética.

**Platão** — Depende da forma ideal da ata.

**Diógenes** — Salvei em texto puro. Boa noite.

*Na manhã seguinte, os filósofos encontraram uma inscrição nova à entrada da Academia. Não estava assinada; como de costume, foi atribuída a Sócrates, que nunca escreveu uma linha.*

> **Não entre aqui quem não estiver disposto a descobrir que estava errado.**

*Abaixo, a carvão, em outra letra: “E tragam o próprio carregador.”*

---

## Nota de encerramento

Este diálogo é apócrifo no sentido mais honesto do termo: nenhum dos filósofos aqui reunidos disse o que se lhe atribui, e vários deles sequer poderiam ter comparecido à mesma reunião. O calendário, como se viu, não foi consultado.

A tradição emprestou os adereços: a inscrição à porta da Academia, que barrava quem não soubesse geometria; o barril de Diógenes e o que ele pediu a Alexandre; o frango depenado; o naufrágio de Hipaso; o nó de Górdio; o rio de Heráclito; a corrida que Zenão não deixa terminar. Boa parte dessa tradição também é apócrifa — o que só recomenda o método.

As dificuldades, essas, não são anedota. Um teste aprovado só garante o que o seu contrato permite concluir. A raiz de dois não cabe em fração alguma, por maior que seja o denominador. Convergir não é terminar. Sombras iguais não garantem objetos iguais. E existir, representar, identificar e encontrar continuam sendo verbos diferentes.

Contraexemplos são bem-vindos: abra uma issue. Sócrates solicitará mais informações.

---

*Edição em Markdown: a aparência depende de onde for publicada. Protágoras considera isso uma funcionalidade.*
