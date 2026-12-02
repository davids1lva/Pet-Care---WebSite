# E8 — Guião da Apresentação Final

## Identificação do projeto

- **Projeto:** PetCare
- **Unidade Curricular:** Programação Web — Cliente
- **Curso:** Licenciatura em Engenharia Informática
- **Instituição:** ISLA Gaia
- **Duração prevista:** 20 minutos

---

## 1. Introdução e apresentação do projeto

**Duração: 2 minutos**

O PetCare é um website dedicado a cuidados e serviços para animais de estimação, desenvolvido ao longo das oito etapas da unidade curricular de Programação Web — Cliente.

O objetivo principal foi desenvolver um website funcional, responsivo e acessível, aplicando os conhecimentos adquiridos em HTML, CSS, frameworks e JavaScript.

O website é constituído por oito páginas: página inicial, serviços, galeria, sobre nós, contactos, artigo, acessibilidade e comparação de frameworks.

Nesta última etapa, centrámo-nos na implementação de funcionalidades JavaScript, na correção dos problemas identificados na E7, na publicação do website e nas validações finais.

**Demonstrar:**

- Página inicial;
- Estrutura e organização do website;
- Menu de navegação;
- Serviços disponibilizados.

---

## 2. Funcionalidades JavaScript

**Duração: 4 minutos**

Na E8 foram desenvolvidas três funcionalidades JavaScript principais, integradas no ficheiro `petcare.js`.

### 2.1. Validação acessível do formulário

Foi implementado um sistema de validação que verifica os dados introduzidos pelo utilizador antes de aceitar o formulário. São apresentadas mensagens de erro específicas, permitindo identificar os campos que necessitam de correção.

O formulário inclui a validação dos campos obrigatórios, do endereço de correio eletrónico e do telefone, quando preenchido, a restrição de datas passadas, a ocultação da data na opção de esclarecimento de dúvidas, a gestão do foco e a mensagem de validação com sucesso.

**Demonstrar:**

- Submeter o formulário vazio;
- Introduzir um endereço de correio eletrónico ou telefone inválido;
- Tentar selecionar uma data passada;
- Selecionar a opção de esclarecimento de dúvidas;
- Preencher corretamente o formulário e mostrar a mensagem de sucesso.

Explicar que o formulário realiza a validação no lado do cliente, não estando associado a um sistema real de envio de mensagens.

### 2.2. Filtro interativo da galeria

Foi implementado um filtro que permite apresentar fotografias de acordo com a categoria selecionada pelo utilizador. A filtragem é realizada dinamicamente através de JavaScript, sem necessidade de recarregar a página.

**Demonstrar:**

- Selecionar diferentes categorias;
- Mostrar a atualização da galeria e do contador de fotografias;
- Repor todas as imagens;
- Apresentar um excerto do código responsável pela filtragem.

### 2.3. Alternador de tema

Foi implementado um alternador entre a versão diurna e noturna. A preferência é armazenada através do `localStorage`, mantendo-se após o recarregamento da página e durante a navegação pelo website.

**Demonstrar:**

- Ativar a versão noturna;
- Navegar entre diferentes páginas e recarregar a página;
- Confirmar que a preferência foi mantida;
- Abrir as ferramentas de desenvolvimento através de F12;
- Aceder a Application → Local Storage → Endereço do website;
- Mostrar a chave `petcare-tema-escuro` e a alteração do seu valor;
- Regressar à versão diurna;
- Mostrar a utilização do `localStorage` no ficheiro `petcare.js`.

---

## 3. Melhorias visuais, responsividade e acessibilidade

**Duração: 3 minutos**

Durante a E8 foram realizadas várias melhorias na apresentação visual e na experiência de utilização do website. A folha de estilos complementar `e8.css` é responsável pela estilização das novas funcionalidades e pelos ajustes visuais.

### Principais melhorias

- Integração da versão noturna nas diferentes páginas;
- Adaptação do menu a dispositivos móveis e integração do alternador de tema;
- Melhoria da identificação da página ativa;
- Personalização dos cartões da equipa e efeitos de profundidade e animação;
- Adaptação do filtro da galeria a dispositivos móveis;
- Melhorias na apresentação do formulário;
- Integração de um mapa interativo na página de contactos.

O website adapta-se a diferentes dimensões de ecrã através de técnicas de CSS responsivo e media queries.

**Demonstrar:**

- Website em resolução de computador e de telemóvel;
- Abertura e fecho do menu móvel e alternador de tema;
- Animações dos cartões da equipa;
- Filtro da galeria em resolução móvel;
- Mapa interativo com a localização do ISLA Gaia, deslocamento e zoom;
- Excerto das media queries utilizadas.

---

## 4. Comparação de frameworks e correções da E7

**Duração: 3 minutos**

Na E7 foi desenvolvida uma página destinada à comparação de Bootstrap 5.3.8, Foundation 6.9.0 e W3.CSS 4. O objetivo foi implementar o mesmo componente utilizando diferentes frameworks e comparar as respetivas características.

Após o feedback recebido na apresentação da E7, verificámos que era necessário melhorar a personalização dos componentes, uma vez que inicialmente apenas o componente Bootstrap apresentava uma personalização CSS própria.

Foram utilizadas folhas de estilo específicas para cada framework e uniformizada a cor de fundo dos componentes, permitindo uma comparação visual mais equilibrada.

### Ficheiros utilizados

- `bootstrap.html`;
- `bootstrap-custom.css`;
- `foundation.html`;
- `foundation-custom.css`;
- `w3.html`;
- `w3-custom.css`;
- `demo.css`.

Foram utilizadas estruturas independentes através de iframes, evitando interferências entre os estilos das diferentes frameworks.

### Resultados da comparação

| Critério | Bootstrap | Foundation | W3.CSS |
|---|---:|---:|---:|
| CSS transferido (medição E7) | 23,7 kB | 15,0 kB | 5,8 kB |
| Linhas HTML | 7 | 5 | 5 |
| Linhas CSS próprio | 12 | 10 | 11 |
| Declarações CSS próprias | 6 | 4 | 5 |
| Regras CSS próprias | 3 | 3 | 3 |
| Contraste do botão | 6,30:1 | 6,30:1 | 6,30:1 |

Os valores em kB correspondem às medições realizadas na E7, enquanto as contagens do código personalizado refletem as alterações efetuadas na E8.

A escolha da framework não depende exclusivamente da dimensão dos ficheiros, devendo também considerar a facilidade de implementação, personalização, documentação, responsividade e adequação às necessidades do projeto.

**Demonstrar:**

- Página de comparação e os três componentes;
- Semelhanças e diferenças visuais;
- Folhas de estilo personalizadas;
- Tabela comparativa atualizada;
- Método de medição dos ficheiros em kB;
- Documento de decisão fundamentada da framework.

Explicar a escolha final da framework, tendo em consideração as necessidades do projeto PetCare.

---

## 5. Artigo académico e experiência prática com IA

**Duração: 4 minutos**

### 5.1. Enquadramento (30 segundos)

O artigo académico tem como título «O Papel da Inteligência Artificial na Avaliação da Acessibilidade Web» e procura compreender de que forma a IA pode ajudar a identificar problemas de acessibilidade em websites.

Foram analisadas três aplicações principais: identificação de problemas em imagens, análise de código HTML e apoio à interpretação de relatórios de acessibilidade.

### 5.2. Metodologia e prompt utilizado (1 minuto e 30 segundos)

Para complementar a investigação teórica, foram submetidas cinco imagens do website PetCare ao Gemini, utilizando o mesmo prompt em todas as interações.

O prompt foi estruturado para orientar o Gemini na elaboração de textos alternativos adequados a utilizadores de leitores de ecrã. Foram definidas regras para evitar descrições demasiado longas, informações inventadas e expressões desnecessárias. Foi também considerada a possibilidade de utilizar um atributo `alt` vazio em imagens meramente decorativas.

**Prompt utilizado, conforme apresentado na secção 5.1 do artigo final:**

> Analisa esta imagem de um website sobre cuidados e serviços para animais de estimação.
>
> O objetivo é criar um texto alternativo (atributo alt do HTML) adequado para utilizadores que recorrem a leitores de ecrã.
>
> Regras:
>
> - Descreve apenas aquilo que é visualmente identificável.
> - Utiliza uma frase curta, clara e objetiva.
> - Não comeces com expressões como "Imagem de" ou "Fotografia de".
> - Não inventes informações que não estejam visíveis.
> - Tem em conta o contexto de um website PetCare.
> - Se a imagem for meramente decorativa, indica que poderá ter um atributo alt vazio.
>
> Apresenta:
>
> - Uma descrição do que observas.
> - O texto alternativo recomendado.
> - Uma breve justificação da escolha.

**Explicar durante a apresentação:**

A utilização do mesmo prompt permitiu manter as instruções consistentes e facilitar a comparação das cinco respostas. A justificação pedida ao Gemini permitiu analisar não apenas a descrição proposta, mas também a razão apresentada para a sua escolha.

**Demonstrar:**

- Figura 1 — Captura do prompt utilizado;
- Figura 2 — Fotografia do passeio dos três cães;
- Figura 3 — Resposta do Gemini, identificando a descrição, o texto alternativo e a justificação.

Não é necessário ler o prompt integralmente: destacar o objetivo, as regras principais e os três elementos solicitados.

### 5.3. Avaliação e resultados (1 minuto)

As respostas foram avaliadas segundo cinco critérios, classificados de 1 a 5: precisão, clareza, objetividade, adequação ao contexto PetCare e utilidade para a acessibilidade.

| Imagem analisada | Média |
|---|---:|
| Homem com colete PetCare | 5,0/5 |
| Gato no arranhador | 5,0/5 |
| Cão dourado no relvado | 4,8/5 |
| Tosquia de um cão | 5,0/5 |
| Passeio de três cães | 5,0/5 |
| **Média global** | **4,96/5** |

A fotografia do cão dourado no relvado obteve 4/5 no critério de precisão, devido à descrição ligeiramente genérica do movimento, resultando numa média de 4,8/5 para essa imagem.

**Demonstrar:** a tabela de resultados e a Figura 4, correspondente ao cão dourado no relvado.

### 5.4. Análise crítica e conclusão da experiência (1 minuto)

Os resultados evidenciam o potencial da IA na criação de propostas iniciais de texto alternativo. No entanto, a avaliação foi realizada no âmbito do trabalho, sobre apenas cinco imagens, e não constitui uma validação automática de conformidade com as WCAG. Também não foram medidos os tempos de execução.

A IA não conhece necessariamente a função editorial de cada imagem na página. Por isso, a decisão sobre a relevância da descrição e sobre a utilização de um atributo `alt` vazio deve ser revista por uma pessoa.

Concluímos que a IA é uma ferramenta complementar e não substitui a avaliação humana.

**Demonstrar:**

- Análise crítica na página do artigo;
- Declaração de utilização de IA;
- Descarregamento do artigo completo em PDF.

---

## 6. Publicação, validações e documentação final

**Duração: 3 minutos e 30 segundos**

### 6.1. Publicação do website

O website foi publicado através do serviço de alojamento gratuito InfinityFree, ficando disponível publicamente. Foram transferidos os ficheiros necessários para o alojamento e realizados testes após a publicação, incluindo em dispositivos móveis reais.

**Demonstrar:** website publicado, URL público, painel de alojamento e evidências da publicação.

### 6.2. Validação HTML e CSS

Foram utilizadas as ferramentas de validação do W3C para verificar a existência de erros no código HTML e CSS. As validações realizadas apresentaram zero erros.

**Demonstrar:** resultados dos validadores HTML e CSS e evidências guardadas na documentação.

### 6.3. Auditorias de acessibilidade

Foram realizadas auditorias através do Lighthouse, complementando as verificações anteriormente efetuadas com o WAVE.

Nas auditorias Lighthouse em modo Mobile, as oito páginas do website obtiveram uma classificação de 100/100 em Acessibilidade e SEO.

Estes resultados demonstram o cumprimento das verificações automáticas realizadas, mas não garantem uma conformidade integral com todos os critérios das WCAG.

**Demonstrar:** resultados do Lighthouse, evidências das oito páginas e declaração de acessibilidade.

### 6.4. Testes JavaScript

Foram realizados testes às funcionalidades JavaScript implementadas, verificando o seu comportamento e a existência de possíveis erros na consola do navegador.

**Demonstrar:** abrir as ferramentas de desenvolvimento através de F12, aceder ao separador Console, utilizar as funcionalidades e confirmar a ausência de erros durante a demonstração.

### 6.5. Repositório e documentação

O repositório GitHub contém o código-fonte, o histórico de desenvolvimento e a documentação das diferentes etapas.

**Demonstrar:** repositório GitHub, release E8, README, organização dos ficheiros, checklist da E8, relatórios de validação, testes JavaScript, evidências da publicação e documento de contribuições individuais.

---

## 7. Conclusão

**Duração: 30 segundos**

Ao longo das oito etapas conseguimos desenvolver um website funcional, responsivo e com especial atenção à acessibilidade.

A E8 permitiu consolidar os conhecimentos adquiridos, implementar funcionalidades interativas, corrigir os problemas identificados nas etapas anteriores e disponibilizar publicamente o projeto.

O PetCare representa a aplicação prática dos conhecimentos adquiridos ao longo da unidade curricular de Programação Web — Cliente.

Obrigado pela atenção. Estamos disponíveis para responder a questões.

---

## 8. Distribuição do tempo

| Tema | Duração |
|---|---:|
| Introdução e apresentação do projeto | 2 minutos |
| Funcionalidades JavaScript | 4 minutos |
| Melhorias visuais e responsividade | 3 minutos |
| Comparação de frameworks | 3 minutos |
| Artigo académico e experiência com IA | 4 minutos |
| Publicação, validações e documentação | 3 minutos e 30 segundos |
| Conclusão | 30 segundos |
| **Total** | **20 minutos** |

---

**Website público:** https://petcare.freedev.app/

**Repositório:** https://github.com/davids1lva/Pet-Care---WebSite

**PetCare — ISLA Gaia | Programação Web — Cliente | E8 | 2026**
