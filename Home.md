# **INTRODUÇÃO**

## Nome do aplicativo: PUHAN 葡汉

Mandarim é o nome dado a principal variação da língua chinesa, é, também, a língua oficial da República Popular da China e, desse modo, o idioma mais falado no mundo.
Com o investimento do capital chinês nos mais diversos países, incluindo o Brasil, devido ao crescimento econômico da China, aprender Mandarim torna-se um diferencial de quem observa as tendências globais nos mais diversos setores e pensa a longo prazo. 
Atualmente, a maioria dos aplicativos de idiomas que focam no Mandarim são desenvolvidos apenas em inglês. Dessa maneira, este aplicativo tem como objetivo trazer conteúdos relevantes ao aprendizado da língua chinesa para falantes nativos de português. Além disso, deseja-se expandir as fronteiras do conhecimento dos usuários do aplicativo com notas culturais e históricas, aproximando, assim, a China do Brasil - dada que esta é a principal parceira comercial do Brasil -, desse modo, expande-se as possibilidades no aprendizado de idiomas e nos familiarizamos com uma nova cultura, e possivelmente, estreitamos relações comerciais.
O aplicativo será desenvolvido em Kotlin, a arquitetura será baseada em MVC. A aplicação será avaliada e testada a partir da realização de testes de interface com o padrão robot utilizando o framework Espresso. Inicialmente, será utilizado o firebase para a leitura e armazenamento de dados, permitindo assim, o uso de dados persistentes, ou seja, mesmo offline o uso será continuado/possível. 
 
## **METODOLOGIA**

### Arquitetura

A arquitetura do projeto será baseada em Model-View-Controller. O padrão de desenvolvimento MVC é uma maneira de organização de código. A arquitetura do projeto é divida em camadas e cada camada tem a sua função. 

Model: define o que é cada objeto. No projeto em questão a model define o que uma lição, isto é, o título, a descrição e o número da lição. Além a model pode ser definida como a camada de dados, ou seja, lida com a base de dados, nesse caso vindos firebase.

View: é a camada de interface do usuário, lida com a visualização dos provenientes da model

Controller: é a conexão entre o sistema e o usuário, ou seja, é o link entre model e view, recebe entradas do usuário e notificações dos seus demais comportamentos, como cliques e etc. Atualiza a model, quando necessário.

Figura 1 - Diagrama do MVC passivo

![](https://cdn-images-1.medium.com/max/1200/0*EAXJJG_r9OutrtlF.png)

Fonte: [Florina Muntenescu - Android Architecture Patterns Part 1: Model-View-Controller](https://medium.com/upday-devs/android-architecture-patterns-part-1-model-view-controller-3baecef5f2b6)

Vale ressaltar, que o diagrama acima, que representa a uma implementação passiva do MVC, será o utilizado como referência para o projeto.

### Dados

Os dados a serem utilizados inicialmente serão texto e imagens. Porém, futuramente pretende-se utilizar áudio e vídeo.

### CASO DE USO

### **Situação 1:** 
Revisar o conteúdo de Mandarim estudado a fim de reforçar o aprendizado e capacitar o usuário a desenvolver conversas em chinês.

**Cenário:** O usuário que estuda Mandarim, mas não tem muito tempo para rever as lições e conteúdo aprendido nas aulas em casa devido as suas diversas ocupações, faculdade, trabalho, casa e etc., logo ele decide manter os seus estudos nos pequenos intervalos, como, por exemplo, no transporte público, no almoço do trabalho e etc. O sistema permite revisões rápidas de conteúdo que colabora para o estudo de certificações HSK, por exempl**o.

**Tarefas:**
Iniciar uma aula: o usuário seleciona uma aula e explora o seu conteúdo, revendo caracteres, gramática e leitura de texto.

### **Situação 2:** 
O usuário viaja à China (ou Taiwan) ou trabalha com chineses e precisa estabelecer uma comunicação rápida, como apresentar-se ou pedir informações. 

**Cenário:** O usuário precisa estabelecer comunicação com algum falante nativo de chinês. A aplicação possui uma feature de expressões permitindo o usuário reproduzir as frases ou mostrar a tela do celular.

**Tarefas:**
Inicializar a feature de expressões: seleciona o tema desejado e explora o seu conteúdo.

### **Situação 3:** 
Estabelecer o primeiro contato com a língua, dado o desejo de aprendê-la.

**Cenário:** O usuário, na posse de aplicativo, deseja ter o primeiro contato com a língua devido ao desejo de aprendê-la.

**Tarefas:**
Explorar o conteúdo das aulas e das expressões disponíveis na aplicação.








