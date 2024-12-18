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
![image](https://github.com/user-attachments/assets/09a7c524-2d33-458d-9317-eb70a6b73be1)

 *2. Registo*

Para usufruir da aplicação, o utilizador deve de se registar na mesma. Para o efeito, são
pedidos os campos nome, nome de utilizador, email, idade, gênero, número de telemóvel, password e confirmar password.
	
![image](https://github.com/user-attachments/assets/b2b4664f-d2dd-4e37-a117-0006807070a4)

*3. Login*

Para entrar na aplicação, o utilizador deve inicar sessão na mesma, para isso deve fornecer o email e password que usou para criar a sua conta.

![image](https://github.com/user-attachments/assets/5571d871-ffbb-42f9-bfa2-d8c7e6191e41)


 *4. Perfil*

O utilizador poderá visualizar os seus dados pessoais, selecionando a opção “Perfil”.

![image](https://github.com/user-attachments/assets/fe05d897-4acb-4fb8-92de-42653f85c141)


 *5. My Rides*


A página MyRides da aplicação apresenta uma lista das viagens do utilizador, distinguindo entre as boleias em que ele é o condutor e aquelas em que participa como passageiro. Quando o utilizador é o condutor, pode visualizar os detalhes da boleia para iniciar a viagem ou cancelá-la, consultar os pedidos de outros utilizadores para se juntarem à boleia e gerir os participantes, incluindo a possibilidade de os remover. Nas boleias onde é passageiro, o utilizador pode ver os detalhes da viagem ou optar por sair da mesma. No canto superior direito, há um botão para adicionar uma nova boleia, que direciona o utilizador para a página de criação de viagem.

![MyRides](https://github.com/user-attachments/assets/cafb0c54-ec8c-4fce-972e-8ffa03c6d8d4)


 *6. Create a Ride*

A página CreateRide foi concebida para permitir ao utilizador criar uma nova boleia, preenchendo informações essenciais sobre o trajeto. Inclui campos editáveis para o ponto de partida, destino, data de partida, hora de chegada prevista e número de lugares disponíveis. Adicionalmente, dispõe de opções com caixas de seleção (checkboxes) para indicar se são permitidos animais, bagagens ou fumar durante a viagem. Para enriquecer a experiência do utilizador, a página apresenta um mapa, que oferece uma visão clara da rota entre o ponto de partida e o destino final.

![Screenshot_11](https://github.com/user-attachments/assets/22fd9561-0dda-4edd-9040-05b1cf0b9569)


 *7. My Rides - ManageRequests*


Esta tela permite ao condutor visualizar os pedidos de outros utilizadores para se juntarem à sua boleia. Para cada pedido, é indicado se o utilizador pretende seguir a rota padrão ou optar por um ponto de pickup e dropoff diferente. O condutor pode então aceitar ou recusar os pedidos; caso aceite, o utilizador é adicionado à sua boleia.

![ManageRequests](https://github.com/user-attachments/assets/95be00e9-e350-4b88-8d3b-2a77a10f5521)

 *8. My Rides - Travelers*

Esta tela é apresentada quando existem utilizadores na boleia do condutor. Aqui, o condutor pode visualizar os detalhes de cada utilizador, incluindo o seu email e os respetivos pontos de pickup e dropoff. Caso seja necessário, o condutor tem a opção de remover um utilizador da boleia.

![GerirPassageiros](https://github.com/user-attachments/assets/92d6906d-d2d3-4050-928e-47cc2f8b7e02)


 *9. Find a Ride*

A página Find Rides foi criada para permitir ao utilizador pesquisar boleias disponíveis e consultar os seus detalhes. Nessa página, o utilizador pode explorar informações sobre cada viagem e, caso esteja interessado, enviar um pedido para se juntar à boleia.

![Screenshot_5](https://github.com/user-attachments/assets/e6d76906-0d20-4b90-b4ae-f1bf5b312281)

*10. Request Ride*

Este ecrã é apresentado quando o utilizador, na página Find Rides, seleciona a opção para pedir uma boleia. Nele, são exibidos os detalhes da viagem específica e um mapa com a rota entre o ponto de partida e o destino. O utilizador pode escolher se deseja seguir a rota normal definida pelo condutor ou uma rota diferente. Caso opte por uma rota diferente, ele pode especificar os pontos de pickup e dropoff diretamente no mapa, bastando clicar nos locais desejados, onde surgem dois marcadores: um para o ponto de pickup e outro para o dropoff.

![Screenshot_9](https://github.com/user-attachments/assets/044ccf35-1a0e-4c15-93b0-ff78b7b3adeb)

*11. Ride Details*

 página Ride Details apresenta os detalhes de uma boleia específica, incluindo o ponto de partida, o ponto de chegada e a lista de utilizadores que participam na boleia.

![Screenshot_6](https://github.com/user-attachments/assets/f9248651-0814-4998-bf99-23e4bab6d9ae)



 *12. Ride’s History*

 A página Ride’s History apresenta o histórico de todas as boleias concluídas, tanto aquelas em que o utilizador participou como condutor, como as em que esteve na posição de passageiro.

![Screenshot_7](https://github.com/user-attachments/assets/d34efc5d-540d-46d5-b700-f5c6411205e2)

 *14. Rate User*

Quando uma boleia é finalizada, na página de histórico, o utilizador tem a opção de avaliar outro participante clicando no botão Rate User. Este botão redireciona para um ecrã onde é possível atribuir uma classificação entre 0 a 5 estrelas. Após a avaliação, o perfil do condutor é atualizado com a nova classificação.

![Screenshot_10](https://github.com/user-attachments/assets/3a452d52-4840-4ded-8861-a3f473f168b2)


 *14. Settings*


A página “Settings” permite habilitar ou desabilitar notificações e alterar o idioma. A tela inclui um Switch para ativar as notificações e um botão para alterar o idioma, que abre um menu suspenso com as opções de "English" e "Português". Caso o idioma seja alterado, a configuração do sistema é atualizada e a tela é recarregada. 
![Screenshot_8](https://github.com/user-attachments/assets/6dd8e0b5-562f-42ec-99a7-dc92735f9958)

 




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

#### 4.5 Retrofit

### Configuração do Retrofit
O Retrofit foi configurado para facilitar a comunicação com a API do Google Maps. Foi implementado um singleton chamado RetrofitInstance, que define a URL base da API (https://maps.googleapis.com/) e utiliza o conversor Gson para processar respostas no formato JSON. A interface GoogleDirectionsApi mapeia os endpoints necessários:

getCoordinates: Converte endereços em coordenadas geográficas.
getDirections: Obtém rotas entre dois pontos.

```kotlin
object RetrofitInstance {
    private const val BASE_URL = "https://maps.googleapis.com/"
    val api: GoogleDirectionsApi by lazy {
        Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(GoogleDirectionsApi::class.java)
    }
}

```

### Conversao dos endereços para coordenadas

Utilizando o endpoint getCoordinates, foi implementado o método getLatLngFromAddress, que recebe um endereço, faz a requisição para a API, e retorna as coordenadas (latitude e longitude). Isso é essencial para localizar pontos no mapa.

```kotlin
suspend fun getLatLngFromAddress(address: String, context: Context): Pair<Double, Double>? {
    val response = RetrofitInstance.api.getCoordinates(
        address = address,
        apiKey = context.getString(R.string.google_maps_key)
    )
    return Pair(response.results[0].geometry.location.lat, response.results[0].geometry.location.lng)
}
```
### Exibição de rotas no mapa

A funcionalidade principal é buscar e exibir rotas entre dois pontos no Google Maps. O método fetchAndDisplayRoute utiliza o endpoint getDirections para obter os pontos da rota (em formato polilinha) e exibe no mapa:

Busca origem e destino: Primeiro, os endereços são convertidos em coordenadas.

Desenho da rota: A rota é decodificada e exibida no mapa com marcadores nos pontos inicial e final.

Ajuste da câmera: O mapa é centralizado para mostrar toda a rota.
```kotlin
suspend fun fetchAndDisplayRoute(
    googleMap: GoogleMap,
    origin: String,
    destination: String,
    context: Context
) {
    val originLatLng = getLatLngFromAddress(origin, context)
    val destinationLatLng = getLatLngFromAddress(destination, context)
    val response = RetrofitInstance.api.getDirections(
        origin = "${originLatLng.first},${originLatLng.second}",
        destination = "${destinationLatLng.first},${destinationLatLng.second}",
        apiKey = context.getString(R.string.google_maps_key)
    )
    val polylinePoints = PolyUtil.decode(response.routes[0].overview_polyline.points)
    googleMap.addPolyline(PolylineOptions().addAll(polylinePoints).width(10f).color(Color.BLUE))
}

```

### Data Class

Foram criadas classes de dados para mapear as respostas JSON da API, como GeocodingResponse para coordenadas e DirectionsResponse para as rotas. Essas classes permitem interpretar facilmente os resultados retornados pela API.

#### 4.6 Notificao 
As notificações foram configuradas para informar o usuário sobre eventos importantes. Foi utilizada a biblioteca NotificationCompat para criar notificações compatíveis com várias versões do Android.
Foi adicionado a permissão POST_NOTIFICATIONS no arquivo AndroidManifest.xml, garantindo a exibição de notificações.

### Criação de Notificações
Foi implementado o método sendNotification para criar notificações com título, mensagem e ícone. Em dispositivos com Android 8.0 (Oreo) ou superior, configuramos um canal de notificação obrigatório através do método createNotificationChannel.

```kotlin
fun sendNotification(context: Context, title: String, message: String) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU &&
        ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED
    ) return

    val builder = NotificationCompat.Builder(context, "1001")
        .setSmallIcon(android.R.drawable.ic_dialog_info)
        .setContentTitle(title)
        .setContentText(message)
        .setPriority(NotificationCompat.PRIORITY_DEFAULT)
        .setAutoCancel(true)

    NotificationManagerCompat.from(context).notify(1001, builder.build())
}
```

#### 4.7 Sensor Luminosidade

Para gerir a luminosidade da tela de acordo com o nível da bateria, implementamos um ajuste automático utilizando permissões do sistema e BroadcastReceiver.

Para alterar a luminosidade, é necessária a permissão WRITE_SETTINGS. Essa permissão deve ser solicitada manualmente ao usuário. No arquivo AndroidManifest.xml, adicionamos:

<uses-permission android:name="android.permission.WRITE_SETTINGS" />

### Ajuste da Luminosidade
O método adjustBrightness altera a luminosidade da tela:

Verifica se a permissão WRITE_SETTINGS foi concedida com Settings.System.canWrite(context).
Ajusta o brilho para um valor entre 0 e 255 usando Settings.System.putInt.

```kotlin
fun adjustBrightness(context: Context, brightness: Int) {
    if (Settings.System.canWrite(context)) {
        val brightnessValue = brightness.coerceIn(0, 255)
        Settings.System.putInt(
            context.contentResolver,
            Settings.System.SCREEN_BRIGHTNESS,
            brightnessValue
        )
        Log.d("Brightness", "Brilho ajustado para: $brightnessValue")
    } else {
        Log.e("Brightness", "Permissão WRITE_SETTINGS não concedida.")
    }
}
```

### Monitoramento da Bateria
A classe BatteryReceiver utiliza um BroadcastReceiver para monitorar o nível da bateria:

onReceive: Obtém o percentual da bateria e, se estiver abaixo de 15%, ajusta o brilho para um valor baixo (ex: 50). Caso contrário, restaura para um valor normal (ex: 150).
```kotlin
class BatteryReceiver(private val context: Context) : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        val level = intent.getIntExtra(BatteryManager.EXTRA_LEVEL, -1)
        val scale = intent.getIntExtra(BatteryManager.EXTRA_SCALE, -1)
        val batteryPct = level / scale.toFloat() * 100

        if (batteryPct <= 15) {
            adjustBrightness(context, 50) // Brilho baixo
        } else {
            adjustBrightness(context, 150) // Brilho normal
        }
    }
}
```
### Links importantes
### Links importantes

- [Github](https://github.com/JoaoGuerra16/TrabalhoCMU/tree/Development)

- [Figma](https://www.figma.com/design/t9xMMqOKHjk6f8mRX2dvA9/CMU?node-id=0-1&node-type=canvas&t=O8eutpKQ0Pmau9aY-0)










