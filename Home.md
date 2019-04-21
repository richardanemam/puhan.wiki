# **INTRODUÇÃO**

## Nome do aplicativo: PUHAN 葡汉

Mandarim é o nome dado a principal variação da língua chinesa, é, também, a língua oficial da República Popular da China e, desse modo, o idioma mais falado no mundo.
Com o investimento do capital chinês nos mais diversos países, incluindo o Brasil, devido ao crescimento econômico da China, aprender Mandarim torna-se um diferencial de quem observa as tendências globais nos mais diversos setores e pensa a longo prazo. 
Atualmente, a maioria dos aplicativos de idiomas que focam no Mandarim são desenvolvidos apenas em inglês. Dessa maneira, este aplicativo tem como objetivo trazer conteúdos relevantes ao aprendizado da língua chinesa para falantes nativos de português. Além disso, deseja-se expandir as fronteiras do conhecimento dos usuários do aplicativo com notas culturais e históricas, aproximando, assim, a China do Brasil - dada que esta é a principal parceira comercial do Brasil -, desse modo, expande-se as possibilidades no aprendizado de idiomas e nos familiarizamos com uma nova cultura, e possivelmente, estreitamos relações comerciais.
O aplicativo será desenvolvido em Kotlin, a arquitetura será baseada em MVC. A aplicação será avaliada e testada a partir da realização de testes de interface com o padrão robot utilizando o framework Espresso. Inicialmente, será utilizado o firebase para a leitura e armazenamento de dados, permitindo assim, o uso de dados persistentes, ou seja, mesmo offline o uso será continuado/possível. 
 
# **METODOLOGIA**

## Arquitetura

A arquitetura do projeto será baseada em Model-View-Controller. O padrão de desenvolvimento MVC é uma maneira de organização de código. A arquitetura do projeto é divida em camadas e cada camada tem a sua função. 

Model: define o que é cada objeto. No projeto em questão a model define o que uma lição, isto é, o título, a descrição e o número da lição. Além a model pode ser definida como a camada de dados, ou seja, lida com a base de dados, nesse caso vindos firebase.

View: é a camada de interface do usuário, lida com a visualização dos provenientes da model

Controller: é a conexão entre o sistema e o usuário, ou seja, é o link entre model e view, recebe entradas do usuário e notificações dos seus demais comportamentos, como cliques e etc. Atualiza a model, quando necessário.

Figura 1 - Diagrama do MVC passivo




