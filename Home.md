### Relatório de CMU

Projeto **RideMate**

Feito por

Grupo 19 

8200098 - João Guerra

8200102 - Miguel Barbosa



### Introdução

Este trabalho foi realizado no âmbito da unidade curricular de Computação Móvel e Ubíqua (CMU) e tem como principal objetivo integrar os conhecimentos adquiridos ao longo do semestre. O projeto "RideMate" visa a implementação de uma aplicação Android voltada para a gestão e organização de boleias. A aplicação permite aos utilizadores criar, visualizar e participar em boleias com base em vários critérios, como local de partida, destino e disponibilidade de lugares.
A aplicação foi desenvolvida para facilitar a conexão entre motoristas e passageiros, promovendo uma mobilidade mais sustentável e acessível. Através da "RideMate", os utilizadores têm a possibilidade de personalizar as preferências relacionadas com a viagem, como a permissão de animais de estimação, bagagens e fumo. A implementação faz uso de bases de dados locais, como o Room, para o armazenamento de informações sobre as boleias e os utilizadores.
Em termos funcionais, a aplicação permite ao utilizador criar e editar boleias, visualizar boleias disponíveis e participar em viagens que atendem às suas necessidades. A arquitetura da aplicação foi construída de forma a garantir uma experiência de usuário intuitiva, segura e eficiente.


### Requisitos


## RF-001: Registo
| **Descrição** | O sistema deve permitir que os utilizadores façam registo, solicitando nome completo, nome do utilizador, email, gênero, número de telefone e password. |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - O email deverá ser válido.                                                                                                                   |
|                | - O nome do utilizador deve ser único.                                                                                                         |
|                | - A idade mínima para registo é 18 anos.                                                                                                       |
|                | - A password deverá conter: pelo menos uma letra maiúscula (A-Z), uma letra minúscula (a-z), e um número (0-9).                                |
| **Critérios de Aceitação** | - O sistema deve verificar a validade de cada campo inserido, notificando o utilizador com mensagens específicas em caso de erro.  |
|                          | - A confirmação de senha deve corresponder exatamente à senha inicial.                                                               |

---
## RF-002: Login
| **Descrição** | O sistema deve permitir que os utilizadores façam login com as suas credenciais de login (email e password).                                    |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - O email deverá existir na base de dados.                                                                                                     |
|                | - A password deverá corresponder à associada ao email inserido.                                                                               |
| **Critérios de Aceitação** | - O sistema deverá permitir o login do utilizador se todos os campos estiverem corretamente preenchidos.                           |

---

## RF-003: Forgot password
| **Descrição** | O sistema deve permitir que os utilizadores recuperem a sua senha em caso de esquecimento, utilizando o endereço de email associado à conta.    |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - O endereço de email fornecido deve estar associado a um registo existente no sistema.                                                       |
| **Critérios de Aceitação** | - O utilizador deve poder solicitar a recuperação de senha inserindo o seu email na interface de login.                             |
|                          | - Após a solicitação, o sistema deve enviar um email com instruções e um link temporário para redefinir a senha (com validade limitada).|
|                          | - O utilizador deve ser redirecionado para uma página onde pode definir uma nova senha que cumpra os critérios de segurança.         |

---

## RF-004: Visualização e Edição do perfil
| **Descrição** | O sistema deve permitir que os utilizadores visualizem e editem as informações do seu perfil, como nome completo, nome de utilizador, email, etc.|
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Baixo                                                                                                                                          |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - O nome de utilizador deve ser único e não pode ser alterado para um nome já existente.                                                       |
|                | - O email deve ser válido e único no sistema. Alterações no email devem requerer uma nova verificação.                                         |
| **Critérios de Aceitação** | - O utilizador deve poder aceder à página de perfil após login.                                                                     |
|                          | - O sistema deve validar as informações atualizadas e exibir mensagens de sucesso ou erro.                                           |

---

## RF-005: Navegação pela Sidebar
| **Descrição** | O sistema deve disponibilizar uma barra lateral (sidebar) para navegação entre seções como "Perfil", "Minhas boleias", etc.                      |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - A barra lateral deve estar sempre visível enquanto o utilizador estiver logado.                                                              |
| **Critérios de Aceitação** | - O utilizador deve poder clicar nos itens da sidebar e ser redirecionado para as respetivas seções.                               |

---

## RF-006: Procura de boleias
| **Descrição** | O sistema deve permitir que os utilizadores procurem boleias disponíveis com base em critérios como localização e data.                         |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - Apenas boleias que correspondem aos critérios devem ser exibidas.                                                                            |
|                | - Datas selecionadas devem ser futuras ou atuais, nunca no passado.                                                                            |
| **Critérios de Aceitação** | - O sistema deve listar boleias correspondentes com informações como início, destino, lugares, e datas.                            |
|                          | - O utilizador pode ajustar critérios de pesquisa e atualizar os resultados.                                                        |

---


## RF-007: Informações da boleia
| **Descrição** | O sistema deve exibir os detalhes completos de uma boleia selecionada, como ponto de partida, destino final, datas e preferências do motorista. |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - O sistema deve exibir informações precisas e atualizadas.                                                                                   |
| **Critérios de Aceitação** | - O sistema deve exibir todos os detalhes completos.                                                                               |
|                          | - O sistema deve exibir a rota completa da viagem num mapa.                                                                          |

---

## RF-008: Perfil do motorista
| **Descrição** | O sistema deve permitir que o utilizador visualize o perfil completo do motorista ao clicar na sua foto na página de informações da boleia.     |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Critérios de Aceitação** | - O utilizador deve ser redirecionado para uma página que exibe os detalhes do motorista ao clicar na sua foto.                    |

---

## RF-009: Minhas boleias
| **Descrição** | O sistema deve permitir que os utilizadores visualizem todas as suas boleias, tanto as que ofereceram como motoristas quanto as que aceitaram.  |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - Apenas boleias associadas ao utilizador logado devem ser exibidas.                                                                           |
| **Critérios de Aceitação** | - O utilizador deve ter acesso a uma aba chamada "Minhas Boleias" no menu principal ou na barra lateral.                           |

---

## RF-010: Aceitar/Recusar pedidos de boleia
| **Descrição** | O sistema deve permitir que o motorista aceite ou recuse pedidos de boleia feitos por outros utilizadores.                                      |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - O motorista deve ver apenas pedidos de boleia pendentes associados às suas viagens.                                                          |
| **Critérios de Aceitação** | - O sistema deve apresentar uma lista de pedidos com a funcionalidade de aceitar ou recusar.                                       |

---

## RF-011: Criar boleia
| **Descrição** | O sistema deve permitir que os utilizadores criem novas boleias, especificando detalhes como ponto de partida, destino e preferências.          |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - A data e hora de partida não podem ser no passado.                                                                                           |
| **Critérios de Aceitação** | - O utilizador deve ser capaz de criar uma boleia.                                                                                 |

---

## RF-012: Começar/Acabar uma corrida
| **Descrição** | O sistema deve permitir que os motoristas iniciem e finalizem uma corrida a partir da página de detalhes das suas boleias.                      |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - A opção de iniciar a corrida só deve estar disponível para boleias que ainda não começaram.                                                 |
|                | - A opção de finalizar a corrida só deve estar disponível para boleias em andamento.                                                           |
| **Critérios de Aceitação** | - O utilizador deve ser capaz de começar ou acabar a boleia.                                                                       |

---

## RF-013: Informação do Pedido de boleia
| **Descrição** | O sistema deve permitir que o condutor veja as informações de perfil dos passageiros e os pontos de partida e chegada.                          |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Médio                                                                                                                                          |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Critérios de Aceitação** | - O sistema deve apresentar uma página com as informações do passageiro e os pontos de partida e chegada.                          |

---

## RF-014: Avaliação do motorista
| **Descrição** | O sistema deve permitir que os passageiros avaliem o condutor no final de cada boleia.                                                          |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Médio                                                                                                                                          |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Critérios de Aceitação** | - O sistema deve apresentar uma página onde os passageiros possam avaliar o condutor.                                              |

---

## RF-015: Visualizar Pedido de boleia
| **Descrição** | O sistema deve permitir que os utilizadores visualizem os detalhes de um pedido de boleia específico.                                           |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Médio                                                                                                                                          |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Restrições** | - Apenas o motorista associado à boleia ou o passageiro que fez o pedido podem visualizar os detalhes do pedido.                               |
| **Critérios de Aceitação** | - O sistema deve apresentar os detalhes da boleia e o estado do pedido (pendente, aprovado ou recusado).                           |

---

## RF-016: Histórico de boleias
| **Descrição** | O sistema deve permitir que os utilizadores acedam à seção de histórico de boleias, exibindo registos das boleias que deram e usufruíram.        |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Médio                                                                                                                                          |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Critérios de Aceitação** | - O sistema deve apresentar uma página com o histórico de boleias.                                                                 |

---

## RF-017: Definições
| **Descrição** | O sistema deve permitir que os utilizadores acedam à seção de definições para ativar e desativar notificações.                                   |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Médio                                                                                                                                          |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Critérios de Aceitação** | - O sistema deve apresentar uma página com opções para ativar e desativar notificações.                                            |

---

## RF-018: Página Inicial
| **Descrição** | O sistema deve apresentar a página inicial com as opções de login e registo quando o utilizador inicia a aplicação.                             |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Médio                                                                                                                                          |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Critérios de Aceitação** | - O sistema deve apresentar uma página com opções de registo e login.                                                              |

---

## RF-019: Room
| **Descrição** | O sistema deve configurar e implementar Room para realizar operações CRUD de forma eficiente e segura nas entidades da aplicação.               |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| **Prioridade** | Alta                                                                                                                                           |
| **Atores**     | Utilizadores                                                                                                                                   |
| **Critérios de Aceitação** | - Avaliação baseada na configuração e integração do Room para realizar operações CRUD eficientes e seguras.                         |


## Screens

 *1. Página Inicial*

Quando o utilizador inicia a aplicação vai encontrar a página inicial onde poderá escolher entre fazer a autenticação ou registar a sua conta.


 *2. Registo*

Para usufruir da aplicação, o utilizador deve de se registar na mesma. Para o efeito, são
pedidos os campos nome, nome de utilizador, email, idade, gênero, número de telemóvel, password e confirmar password.
	

*3. Login*

Para entrar na aplicação, o utilizador deve inicar sessão na mesma, para isso deve fornecer o email e password que usou para criar a sua conta.



 *4. Perfil*

O utilizador poderá visualizar os seus dados pessoais, selecionando a opção “Perfil”.


 *5. My Rides*


A página MyRides da aplicação exibe uma lista de viagens disponíveis para o utilizador, com detalhes como origem, destino, horários de partida e chegada, lugares disponíveis e data. O utilizador pode filtrar as viagens com base na data selecionada, utilizando um DatePickerDialog. Além disso, há a opção de adicionar uma nova boleia com um botão no canto superior direito, que leva o utilizador à tela de criação de viagem. Para cada viagem, são apresentados os detalhes e, se o usuário estiver a oferecer a viagem, há a possibilidade de cancelá-la, acionando um diálogo de confirmação. A interface é projetada para ser intuitiva e responsiva, permitindo uma navegação fluida entre as opções.


 *6. Create a Ride*


A página CreateRide foi desenvolvida com o objetivo de permitir ao utilizador criar uma nova boleia, inserindo informações essenciais sobre o trajeto. Ela é composta por campos editáveis para o ponto de partida, destino final, data de partida, chegada prevista e número de lugares disponíveis. Além disso, inclui opções para selecionar se são permitidos animais, bagagens ou fumar durante a viagem, através de checkboxes. Para melhorar a experiência do utilizador, a tela também exibe uma imagem de mapa, proporcionando uma visão adicional do contexto da viagem.


 *7. My Rides - Giving a Ride*


Esta tela aparece quando um utilizador clica numa boleia em que ele é o condutor, o utilizador pode visualizar informações como o ponto de partida, destino, data de partida, data prevista de chegada e lugares disponíveis. O utilizador pode ver os pedidos de outros utilizadores para serem passageiros e aceitar/recusar, quando chegar o momento o condutor pode começar a boleia e dar-la como terminada.



 *8. My Rides - Taking a Ride*

Esta tela aparece quando um utilizador clica numa boleia em que enviou pedido para ser um passageito, o utilizador pode visualizar informações como o ponto de partida, destino, data de partida, data prevista de chegada e lugares disponíveis. O utilizador pode o estado do pedido sabendo quando foi aceitado.


 *9. Find a Ride*


A página “Find Rides” foi projetada para permitir ao utilizador pesquisar viagens disponíveis e visualizar os detalhes dessas viagens. A interface exibe um DatePickerDialog para facilitar a escolha do dia da viagem, quando uma data é escolhida, as viagens são filtradas para mostrar apenas aquelas que correspondem à data selecionada, e se nenhuma viagem estiver disponível, uma mensagem de alerta é exibida. Para cada viagem disponível, o usuário pode visualizar informações como o ponto de partida, destino, número de lugares disponíveis, horário de partida, horário de chegada e data.


*10. Ride Details*


A página “Ride Details” aparece quando o utilizador clica numa viagem da tela “Find Rides”,mostrando assim os detalhes da boleia onde são exibidas informações como ponto de partida, destino, data e outras preferências, como se animais ou bagagem são permitidos. Também há um mapa que aparece caso o utilizador marque a opção "Need for a pick up?". Além disso, existe um botão "Pedir viagem" que, ao ser clicado, faz o pedido para se ser um passageiro dessa mesma viagem.



 *11. Ride’s History*


A página de “Ride’s History” permite ao utilizador procurar viagens ao filtrar a data. A seleção de data é feita com um DatePickerDialog e as viagens são filtradas de acordo com a data escolhida. As informações das viagens são exibidas em cards, incluindo detalhes como origem, destino, horários e assentos disponíveis. Caso não haja viagens disponíveis, é exibida uma mensagem. O layout é responsivo, permitindo rolagem e centralização de conteúdo.


 *12. Settings*


A página “Settings” permite habilitar ou desabilitar notificações e alterar o idioma. A tela inclui um Switch para ativar as notificações e um botão para alterar o idioma, que abre um menu suspenso com as opções de "English" e "Português". Caso o idioma seja alterado, a configuração do sistema é atualizada e a tela é recarregada. 



### Funcionalidades

#### 4.1 Jetpack Compose

A nossa aplicação utiliza Jetpack Compose para a construção da interface de utilizador (UI). O Jetpack Compose facilita a criação de interfaces de uma forma declarativa e reativa, permitindo que a UI seja construída de forma mais simples e intuitiva.

4.1.1 **Composição e Estrutura da Navegação**  
Para controlar a navegação entre os varios ecrãs da aplicação, utilizamos os componentes do Jetpack Compose, como o NavHost, composable, Scaffold e ModalNavigationDrawer..

   **NavHost**: O NavHost é responsável por controlar a navegação entre os vários ecrãs da aplicação. Ele mapeia as rotas e associa cada uma delas a um componente específico. A navegação entre os ecrãs é feita através do composable, que garante que a mudança do ecrã seja feita de forma eficiente.

   Exemplo de uso do `NavHost`:

   ```kotlin
   NavHost(navController = navController, startDestination = "splash_screen") {
       composable("splash_screen") { SplashScreen(navController) }
       composable("profile") { Profile(navController) }
  
   }
```

Scaffold:  O Scaffold foi utilizado para manter uma estrutura consistente de layout em todas as telas. Ele permitiu adicionar componentes como a barra de navegação (top bar), o menu lateral (drawer) e a área de conteúdo do ecrã. Com o Scaffold.

Exemplo de uso do Scaffold:
 ```kotlin
Scaffold(
    topBar = { TopAppBar(title = { Text("Perfil") }) },
    content = { padding -> /* Conteúdo da tela */ }
)
```
ModalNavigationDrawer: O ModalNavigationDrawer é usado para criar um menu lateral (sidebar) onde o utilizador pode navegar entre os ecrãs, como o perfil, as definições, ou procurar viagens. O estado do menu é controlado pelo DrawerState, permitindo que o menu seja aberto e fechado de forma intuitiva.

Exemplo de uso do Drawer:
  ```kotlin

ModalNavigationDrawer(
    drawerState = drawerState,
    drawerContent = {
        Sidebar(navController = navController, drawerState = drawerState)
    }
) {
    content()
}
```
4.1.2 Gestão da Navegação
A navegação entre ecrãs da aplicação é controlado pela função MainNavGraph, que mapeia as rotas e associa cada uma delas ao respetivo componente. Utilizamos o NavController para navegar entre os ecrãs, como as de Login, Perfil, Definições e Encontrar Viagens.


4.1.3 Organização do Layout e Interação com o Utilizador
Cada ecrã da aplicação usa componentes principais do Jetpack Compose para organizar o layout e facilitar a interação do utilizador. Componentes como o Text que são usados para exibir informações, títulos e descrições, enquanto os componentes Button, IconButton e Image permitem criar ações interativas, como a navegação entre os ecrãs e a personalização do perfil.

Além disso, utilizámos os componentes Row e Column para organizar os elementos no ecrã, permitindo dispor os itens de forma vertical ou horizontal, dependendo das necessidades. O modificador Spacer foi usado para criar espaços entre os componentes.


#### 4.2 Room
Usamos o Room para armazenar dados localmente no dispositivo, garantindo que se possam aceder às informações rapidamente, mesmo sem uma ligação à internet.

A classe User é definida como uma entidade do Room, representando a tabela user_table na base de dados. Esta tabela armazena informações como nome, email, idade, entre outros dados pessoais dos utilizadores.

Para interagir com a base de dados local, usamos a classe AuthRepository, que define funções para inserir e procurar utilizadores na base dados do Room. 

Função getUserByEmail: Recupera um utilizador da base de dados local através do seu email.
 ```kotlin

suspend fun getUserByEmail(email: String): User? {
    return db.userDao().getUserByEmail(email)
}

```
Função insertUser:Insere um novo utilizador na base de dados local.
```kotlin
suspend fun insertUser(user: User) {
    db.userDao().insertUser(user)
}
```
Com estas funções, conseguimos garantir que os dados do utilizador sejam guardados localmente..

#### 4.3 Firebase
Utilizamos o firebase para a autenticação de utilizadores e armazenamento remoto de dados. O Firebase Authentication é utilizado para autenticar os utilizadores, permitindo o login com email e palavara passe ou com contas do Google. Além disso, o Firebase Firestore é usado para armazenar dados dos utilizadores na nuvem, assegurando que as informações sejam sincronizadas entre dispositivos

A classe AuthRepository é responsável pela comunicação com o Firebase, realizando as operações de login e registo de utilizadores. Aqui estão os principais fluxos:

Autenticação com Firebase
Função loginUser: Realiza o login de um utilizador utilizando o email e a palavra passe através do Firebase Authentication. Se o login for bem-sucedido, o utilizador fica autenticado e pode aceder à aplicação.
```kotlin

suspend fun loginUser(email: String, password: String): Boolean {
    return try {
        val result = auth.signInWithEmailAndPassword(email, password).await()
        result.user != null
    } catch (e: Exception) {
        false
    }
}
```
Função loginWithGoogle: Permite que o utilizador faça login usando a sua conta do Google, através do GoogleSignInAccount
```kotlin

suspend fun loginWithGoogle(account: GoogleSignInAccount): Boolean {
    return try {
        val credential = GoogleAuthProvider.getCredential(account.idToken, null)
        val result = auth.signInWithCredential(credential).await()
        result.user != null
    } catch (e: Exception) {
        false
    }
}
```
Registo de Utilizadores no Firebase
Função registerUser: Esta função faz o registo de novos utilizadores. Primeiramente, verifica se o email já está registado no Firebase. Se não estiver, cria o utilizador e armazena os dados no Firebase Firestore e também na base de dados local usando o Room.

Função saveUserToFirestore: Após o registo do utilizador, os seus dados são armazenados na coleção "users" do Firestore, garantindo que as informações estejam disponíveis em qualquer dispositivo com a mesma conta do Firebase.
```kotlin

val userRef = firestore.collection("users").document(userId)
userRef.set(user).await()
A integração com o Firebase permite que os dados dos utilizadores sejam guardados na nuvem, enquanto o Room garante que as informações sejam armazenadas localmente.
```

#### 4.4 Suporte a Múltiplos Idiomas
A aplicação tem suporte a múltiplos idiomas, permitindo que os utilizadores escolham a língua de sua preferência. A troca de idioma é controlada através de SharedPreferences e alterações no Locale da aplicação, assegurando que o idioma preferido seja mantido entre sessões e aplicado corretamente.


Gestão do Idioma:
Armazenamento e Recuperação do Idioma: O idioma selecionado pelo utilizador é guardado nas SharedPreferences, garantindo que a escolha seja persistida entre reinícios da aplicação. A classe LanguageViewModel é responsável por gerir essa lógica, armazenando e recuperando o idioma em cada execução.

Alteração Dinâmica do Idioma: Quando o utilizador escolhe um novo idioma, a função changeLanguage é chamada. Esta função ajusta o Locale da aplicação, garantindo que os textos da interface sejam exibidos no idioma selecionado. O código responsável por alterar o idioma é o seguinte:
```kotlin
fun changeLanguage(language: String) {
    _selectedLanguage.value = language
    saveLanguageToPrefs(language) // Guarda o idioma nas preferências
    val locale = when (language) {
        "English" -> Locale("en")
        "Português" -> Locale("pt")
        else -> Locale("en") // Idioma padrão
    }
    Locale.setDefault(locale)

    val config = context.resources.configuration
    config.locale = locale
    context.resources.updateConfiguration(config, context.resources.displayMetrics)
}
```
Aplicação do Idioma na Inicialização: Ao iniciar a aplicação, o idioma previamente selecionado é recuperado e aplicado automaticamente. Este processo é feito através da função setAppLanguage na MainActivity, onde o idioma armazenado é lido e o Locale é ajustado conforme necessário.
```kotlin
private fun setAppLanguage() {
    val savedLanguage = sharedPreferences.getString("selected_language", "English") ?: "English"
    val locale = when (savedLanguage) {
        "English" -> Locale("en")
        "Português" -> Locale("pt")
        else -> Locale("en")
    }
    Locale.setDefault(locale)
    val config = resources.configuration
    config.setLocale(locale)
    resources.updateConfiguration(config, resources.displayMetrics)
}
```

Arquivos de Traduções: Para cada idioma suportado, existem arquivos strings.xml específicos, que contêm as traduções dos textos utilizados na interface. 

### Links importantes
### Links importantes

- [Github](https://github.com/JoaoGuerra16/TrabalhoCMU/tree/Development)

- [Figma](https://www.figma.com/design/t9xMMqOKHjk6f8mRX2dvA9/CMU?node-id=0-1&node-type=canvas&t=O8eutpKQ0Pmau9aY-0)









