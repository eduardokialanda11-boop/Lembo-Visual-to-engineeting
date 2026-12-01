LEMBO — Da imagem à documentação de engenharia

Transformando referências visuais em documentação técnica 2D assistida por inteligência artificial.

"Status" (https://img.shields.io/badge/Status-MVP%20em%20valida%C3%A7%C3%A3o-blue)
"IA" (https://img.shields.io/badge/IA-An%C3%A1lise%20visual-purple)
"Supabase" (https://img.shields.io/badge/Backend-Supabase-3ECF8E)
"JavaScript" (https://img.shields.io/badge/JavaScript-ES6-F7DF1E)

1. Sobre o projeto

O LEMBO (Visual-to-Engineering) é uma solução de documentação técnica assistida por inteligência artificial, desenvolvida para transformar fotografias, esboços e imagens de objetos e equipamentos em documentação visual 2D estruturada.

A solução utiliza análise visual por IA para interpretar objetos, identificar componentes, organizar dimensões e gerar representações técnicas que facilitam a compreensão da estrutura do objeto analisado.

O objetivo é reduzir a distância entre uma referência visual e uma documentação técnica organizada, tornando a interpretação de objetos e equipamentos mais acessível.

O LEMBO está em fase de validação do seu MVP, com foco na evolução da qualidade dos desenhos, consistência das vistas e confiabilidade das informações dimensionais.

2. Problema identificado

A transformação de uma referência visual em documentação técnica exige interpretação, identificação de componentes, organização dimensional e representação gráfica.

Esse processo pode ser demorado e exigir conhecimentos específicos de desenho técnico e documentação de engenharia.

O LEMBO procura simplificar essa etapa por meio de análise visual assistida por inteligência artificial.

3. Como funciona

O fluxo principal do LEMBO é organizado em quatro etapas:

1. Envio da imagem: o utilizador fornece uma fotografia, esboço ou imagem de referência.
2. Análise visual: a inteligência artificial interpreta o objeto e identifica os componentes visualmente observáveis.
3. Geração da documentação: o sistema organiza as informações e produz representações técnicas 2D, identificação de componentes e dimensões.
4. Revisão e validação: o resultado pode ser analisado no fluxo de engenharia assistida, respeitando as limitações das informações estimadas.

4. Funcionalidades do MVP

Análise visual assistida por IA

- Interpretação de imagens de objetos e equipamentos.
- Descrição visual do objeto analisado.
- Identificação e classificação preliminar de componentes.
- Organização das informações técnicas.
- Reconhecimento de características estruturais observáveis.

Documentação técnica 2D

O LEMBO contempla cinco tipos de representação:

- Vista frontal.
- Vista superior.
- Vista lateral.
- Vista isométrica.
- Vista explodida.

As representações são geradas a partir da interpretação visual da imagem original. A disponibilidade e o nível de detalhamento podem variar conforme a informação visual disponível.

Identificação de componentes

O sistema organiza os elementos identificados por códigos e descrições, permitindo compreender a composição visual do objeto.

Exemplos:

- Corpo estrutural.
- Portas e painéis.
- Prateleiras.
- Puxadores.
- Elementos de apoio.

Dimensões e cotas

O LEMBO organiza informações dimensionais, incluindo:

- Dimensões gerais do objeto.
- Dimensões de componentes identificados.
- Cotas associadas às representações técnicas.
- Identificação da origem das medidas.

As dimensões podem ser classificadas como fornecidas, observadas, calculadas ou estimadas, conforme a informação disponível.

Quando não existe informação suficiente, a dimensão deve ser identificada como não definida.

Engenharia assistida

O MVP contempla um fluxo de análise assistida, no qual o resultado da interpretação visual é apresentado para revisão antes da finalização.

O objetivo é permitir maior controlo sobre as informações geradas e reduzir o risco de utilização de dados incorretos.

5. Limitações técnicas e responsabilidade

O LEMBO encontra-se em fase de desenvolvimento e validação.

A análise de uma fotografia não garante a obtenção de dimensões reais, geometria exata ou identificação completa de elementos que não estejam visíveis.

Por esse motivo:

- As dimensões estimadas são identificadas como estimativas.
- As representações podem apresentar vistas parciais.
- Elementos não observáveis não devem ser tratados como informações confirmadas.
- As representações possuem finalidade preliminar e didática.
- Os resultados não substituem desenhos executivos, documentação certificada ou validação de profissionais de engenharia.

O LEMBO não é uma ferramenta de fabricação nem fornece instruções de construção. Seu propósito é organizar e apresentar documentação visual técnica preliminar, incluindo orientação visual de montagem ou inspeção, conforme as funcionalidades disponíveis.

6. Tecnologias utilizadas

Frontend

- Lovable — desenvolvimento e prototipação da interface.
- JavaScript — lógica e interatividade.
- HTML5 e CSS3 — estrutura e apresentação da interface.

Backend e infraestrutura

- Supabase — infraestrutura de backend.
- PostgreSQL — armazenamento e organização dos dados.
- Supabase Auth — autenticação de utilizadores.
- Supabase Storage — armazenamento de imagens.
- Supabase Edge Functions — processamento das operações do sistema.
- Deno — ambiente de execução das funções backend.

Inteligência artificial

- OpenAI API — interpretação visual e geração estruturada das informações técnicas.

Ferramentas

- GitHub — controlo de versão e documentação.
- GitHub Pages — publicação da página institucional.

7. Roadmap de desenvolvimento

As próximas evoluções do LEMBO estão organizadas em quatro áreas:

Qualidade dos desenhos técnicos

- Melhorar a consistência geométrica entre as cinco vistas.
- Aumentar o detalhamento das representações.
- Melhorar a correspondência entre componentes e desenhos.
- Evoluir a qualidade da vista explodida.

Precisão dimensional

- Melhorar a estimativa proporcional das dimensões.
- Reforçar a distinção entre medidas reais e estimadas.
- Evoluir os mecanismos de revisão e validação.

Documentação técnica

- Aperfeiçoar a organização das pranchas.
- Evoluir a identificação e a descrição dos componentes.
- Desenvolver o guia visual de montagem e inspeção.

Exportação e interoperabilidade

- Desenvolver exportação de documentação em PDF.
- Avaliar a geração de arquivos DXF.

8. Público-alvo

O LEMBO foi concebido para apoiar atividades relacionadas com:

- Engenharia e projetos mecânicos.
- Marcenarias e serralherias.
- Fabricação de mobiliário e equipamentos.
- Equipas de montagem e manutenção.
- Profissionais que trabalham com interpretação visual de objetos e estruturas.

9. Estado atual do projeto

MVP funcional em fase de validação — Hack Brasil 2026.

O LEMBO já demonstra um fluxo de análise visual assistida por IA e geração de documentação técnica 2D preliminar, incluindo identificação de componentes, representações gráficas e informações dimensionais estimadas.

O desenvolvimento encontra-se concentrado no aperfeiçoamento da qualidade dos desenhos, consistência das representações e confiabilidade das informações geradas.

10. Links do projeto

- Aplicação: https://lembo-visual-to-engeeniring.lovable.app
- Landing page: https://eduardokialanda11-boop.github.io/Lembo-Visual-to-engineeting/

11. Desenvolvimento

Projeto desenvolvido para o Hack Brasil 2026, na área de Logística e Automação.

Autores: Kialanda & Debora

---

LEMBO — Da imagem à documentação de engenharia.

Transformando informação visual em conhecimento técnico estruturado.
