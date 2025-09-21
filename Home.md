# DevTITANS - EQUIPE 03
Equipe formada para a resolucao do hands on da disciplina de Desenvolvimento de Android

## Equipe 😎
* Davi da Silva Ribeiro Castro - Github 👨‍💻: davisrcastro
* Poliana Cavalcante Tomé - Github 👨‍💻: PolianaTome
* Rayron da Costa Magalhães - Github 👨‍💻: rayronmagalhaes
* Matheus Tenazor Arce - Github 👨‍💻: MTarce
* Carlos Gabriel Raposo Melo - Github 👨‍💻: rvposo
* Lucas Viana - Github 👨‍💻: O-orion

## Relatório das Atividades ⚔️
Nesta secao ficaram alocadas as informacoes das tarefas realizadas por esta equipe

### Atividade 1.1 - Donwload do Projeto: Todos os membros desta equipe tiveram exito no clone do projeto.

* Clone o repositorio (https://github.com/mateusPreste/DevTITANS-Hands-On-Android)
* Instale a ultima versão do Android Studio rodando o script install_android_studio.sh
* Rode o Android Studio usando o script run_android_studio.sh
* Abra a versão inicial do PlainText para o desenvolvimento
* Abra o JetCaster para Referência

### Atividade 2.1 - LoginScreen composable: 

Nesta atividade foi criada a interface de login do projeto, como ilustrado na Figura 01 abaixo.

<img width="272" height="607" alt="previewLogin" src="https://github.com/user-attachments/assets/6f7aeffe-a491-4eba-8e6b-ea3d3afd4c2e" />
<img width="272" height="607" alt="Screenshot_20250914_124457" src="https://github.com/user-attachments/assets/237c820f-e5f3-4043-92a3-0c6f9ac4580b" />

Figura 01 - Print do preview a esquerda e executando no emulador a direita.

Dentro do arquivo `login.kt`: Criado um Scaffold para formar a tela utilzando a função TopBarComponent já implementada no arquivo.

```c
Scaffold(
        topBar = {
            TopBarComponent(
                navigateToSettings = { navigateToSettings()},
                navigateToSensores = {}
            )
        },
        containerColor = Color(0xFF3B1E0E) // marrom escuro de fundo
    ) { innerPadding ->
        Column(
            modifier = Modifier
                .padding(innerPadding)
                .padding(1.dp)
                .fillMaxWidth(),
            verticalArrangement = Arrangement.Center,
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            // Cabeçalho verde
            Row(
                modifier = Modifier
                    .fillMaxWidth()
                    .background(Color(0xFFA0C539)),
                verticalAlignment = Alignment.CenterVertically, // centraliza verticalmente
                horizontalArrangement = Arrangement.Center
            ) {
                Image(
                    painter = painterResource(id = R.drawable.ic_launcher_foreground),
                    contentDescription = "Logo",
                    modifier = Modifier
                        .width(80.dp)
                        .height(120.dp)
                )

                Spacer(modifier = Modifier.width(12.dp)) // espaço entre imagem e texto

                Text(
                    text = "\"The most\nsecure password\nmanager\"\nBob and Alice",
                    color = Color.White,
                    fontSize = 16.sp
                )
            }
            Spacer(modifier = Modifier.height(50.dp))

            Text(
                text = "Digite suas credenciais para continuar",
                fontSize = 16.sp,
                color = Color.White,
                textAlign = TextAlign.Center,
            )
            Spacer(modifier = Modifier.height(12.dp))
            // Login
            Row (
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.Center,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(
                    text = "Login:",
                    fontSize = 18.sp,
                    color = Color.White,
                    modifier = Modifier.width(80.dp)
                )
                OutlinedTextField(
                    value = uiState.login,
                    onValueChange = { viewModel.onLoginChanged(it) },
                    modifier = Modifier.width(270.dp),
                    singleLine = true,
                    textStyle = TextStyle(
                        color = Color.White,
                        fontSize = 16.sp,
                        fontWeight = FontWeight.Normal
                    ),
                    colors = TextFieldDefaults.outlinedTextFieldColors(
                        focusedBorderColor = Color(0xFFD2B48C),
                        unfocusedBorderColor = Color.White.copy(alpha = 0.5f),
                        cursorColor = Color.White
                    )
                )
            }
            Spacer(modifier = Modifier.height(10.dp))

            // Senha

            Row (
                verticalAlignment = Alignment.CenterVertically,
                horizontalArrangement = Arrangement.Center,
                modifier = Modifier.fillMaxWidth()
            ) {
                Text(
                    text = "Senha:",
                    fontSize = 18.sp,
                    color = Color.White,
                    modifier = Modifier.width(80.dp)
                )
                OutlinedTextField(
                    value = uiState.password,
                    onValueChange = { viewModel.onPasswordChanged(it)},
                    visualTransformation = PasswordVisualTransformation(),
                    modifier = Modifier.width(270.dp),
                    singleLine = true,
                    textStyle = TextStyle(
                        color = Color.White,
                        fontSize = 16.sp
                    ),
                    colors = TextFieldDefaults.outlinedTextFieldColors(
                        focusedBorderColor = Color(0xFFD2B48C),
                        unfocusedBorderColor = Color.White.copy(alpha = 0.5f),
                        cursorColor = Color.White
                    )
                )
            }

            Spacer(modifier = Modifier.height(15.dp))

            // CheckBox
            Row(
                verticalAlignment = Alignment.CenterVertically
            ) {
                Checkbox(
                    checked = uiState.checked,
                    onCheckedChange = {viewModel.onCheckedChanged(it)},
                )
                Text(
                    text = "Salvar as informações de login",
                    fontSize = 16.sp,
                    color = Color.White
                )

            }

            // Botao
            Button (
                onClick = {
                    if (uiState.login.isNotBlank() && uiState.password.isNotBlank()) {
                        // navega para lista
                        navigateToList()
                    }else {
                        Toast.makeText(
                            context,
                            "Preencha todos os campos",
                            Toast.LENGTH_SHORT
                        ).show()
                    }
                },
                modifier = Modifier.padding(16.dp),
                shape = RoundedCornerShape(8.dp),
                border = BorderStroke(2.dp, Color(0xFF8B4513)),
                colors = ButtonDefaults.buttonColors(
                    contentColor = Color(0xFFD2B48C),
                    containerColor = Color.White
                ),
                enabled = true
            ){
                Text("Enviar")
            }

        }
    }
}

```

O código abaixo se refere ao @preview criado para auxiliar na implementação da tela.

```c
@Preview(showBackground = true)
@Composable
fun PreviewLoginScreen() {
    Login_screen(
        navigateToSettings = {},
        navigateToList = {},
    )
}

```

### Atividade 2.2 - LoginScreen ViewModel:

Nessa atividade foi criado um viewModel para salvar os estados da LoginScreen.

* data class que representa o estado da view e todos seus estados para as entradas de texto e botões
* funções na viewModel que alteram os estados

```c
// Criar data class
data class LoginViewState(
    val login: String = "",
    val password: String = "",
    val checked: Boolean = false
)

```

```c
@HiltViewModel
class LoginViewModel @Inject constructor() : ViewModel() {

    var uiState by mutableStateOf(LoginViewState())
        private set

    fun onLoginChanged(newLogin: String) {
        uiState = uiState.copy(login = newLogin)
    }

    fun onPasswordChanged(newPassword: String) {
        uiState = uiState.copy(password = newPassword)
    }

    fun onCheckedChanged(newChecked: Boolean) {
        uiState = uiState.copy(checked = newChecked)
    }

    fun clearFields() {
        uiState = LoginViewState()
    }
}

```
### Atividade 3.1 - Preferencias ViewModel
Nesta atividade foi desenvolvido o viewModel cujo seu objetivo é salvar os estados da interface Preferences
<img width="473" height="725" alt="image" src="https://github.com/user-attachments/assets/bcf1e908-4d71-40cd-9008-06867ac38aec" />

Requisitos Concluídos:
 * ✔️ data class que representa o estado da view e todos seus estados para as entradas de texto e botões
 * ✔️ funções na viewModel que alteram os estados
 * ✔️ Esse viewModel deve salvar os valores atuais de senha e altera-los

Código do ViewModelPreferences:
```c
  package com.example.plaintext.ui.viewmodel

  import androidx.compose.runtime.getValue
  import androidx.compose.runtime.mutableStateOf
  import androidx.compose.runtime.setValue
  import androidx.lifecycle.SavedStateHandle
  import androidx.lifecycle.ViewModel
  import androidx.lifecycle.ViewModelProvider
  import androidx.lifecycle.createSavedStateHandle
  import androidx.lifecycle.viewmodel.initializer
  import androidx.lifecycle.viewmodel.viewModelFactory
  import dagger.hilt.android.lifecycle.HiltViewModel
  import javax.inject.Inject

  data class PreferencesState(
      var login: String,
      var password: String,
      var preencher: Boolean
  )

  @HiltViewModel
  class PreferencesViewModel @Inject constructor(
      handle: SavedStateHandle,
  ) : ViewModel() {
      var preferencesState by mutableStateOf(PreferencesState(login = "devtitans", password = "123", preencher = true))
          private set

      fun updateLogin(login: String) {
          preferencesState = preferencesState.copy(login = login)
      }

      fun updatePassword(password: String) {
          preferencesState = preferencesState.copy(password = password)
      }

      fun updatePreencher(preencher: Boolean) {
          preferencesState = preferencesState.copy(preencher = preencher)
      }

      fun checkCredentials(login: String, password: String): Boolean{
          return login == preferencesState.login && password == preferencesState.password
      }
  }
```

### Atividade 3.2 - Preferencias Navegação
Nesta atividade foi configurada a navegação para a interface de Preferences

Requisitos Concluídos:
* ✔️ Adicione as entradas correspondentes para a tela de Preferences no NavHost.
* ✔️ Adicione o objeto que representa o destino para Preferences na estrutura Screen (AppState)
* ✔️ Adicione a função de navegação para o destino Preferences (AppState)

Adicione as entradas correspondentes para a tela de Preferences no NavHost.
```c
        composable<Screen.Login>{
            Login_screen(
                navigateToSettings = { appState.navigateToPreferences() },
                navigateToList = {}
            )
        }

        composable<Screen.Preferences> {
            SettingsScreen(
                navController =  appState.navController
            )
        }

```

Adicione o objeto que representa o destino para Preferences na estrutura Screen (AppState)
```c    
    @Serializable
    object Preferences;
```


Adicione a função de navegação para o destino Preferences (AppState)
```c    
    fun navigateToPreferences() {
        navController.navigate(Screen.Preferences)
    }
```
### Atividade 4 - Autenticação
Nessa atividade foi criada uma função para verificar as credenciais do usuário que está fazendo entrada na aplicação.
Foi adicionada a função checkCredentials no Button, onde faz uma comparação com os dados no BD e os que estão sendo colocados na UI. Caso os dados não existam a aplicação exibe um Toast com a mensagem: "Login/Senha inválidos"

```c    
            Button(
                onClick = {
                    if (viewModel.checkCredentials(uiState.login, uiState.password)) {
                        navigateToList()
                    } else {
                        Toast.makeText(
                            context,
                            "Login/Senha inválidos",
                            Toast.LENGTH_SHORT
                        ).show()
                    }
                },
```

### Atividade 6 - Banco de Dados das Senhas
Essa atividade consistiu em desenvolver as tabelas e funções ao redor no banco de dados da aplicação, consistindo nos arquivos:
data/dao/PasswordDao
data/di/DataDiModule
data/model.Password.kt
data/repository/PasswordStore.kt

Password.kt

```c
@Entity(
    tableName = "passwords"
)
@Immutable
data class Password(
    @PrimaryKey(autoGenerate = true)
    @ColumnInfo(name = "id") val id: Int,
    @ColumnInfo(name = "name") val name: String,
    @ColumnInfo(name = "login")val login: String,
    @ColumnInfo(name = "password")val password: String,
    @ColumnInfo(name = "notes")val notes: String? = null
)

@Serializable
@Parcelize
data class PasswordInfo(
    val id: Int,
    val name: String,
    val login: String,
    val password: String,
    val notes: String? = null,
) : Parcelable {
    operator fun getValue(nothing: Nothing?, property: KProperty<*>): Password =
        Password(
            id = id,
            name = name,
            login = login,
            password = password,
            notes = notes
        )
    }
```

PasswordStore.kt

```c
interface PasswordDBStore {
    fun getList(): Flow<List<Password>>
    suspend fun add(password: Password): Long
    suspend fun update(password: Password)
    suspend fun get(id: Int): Password?
    suspend fun save(passwordInfo: PasswordInfo)
    suspend fun isEmpty(): Flow<Boolean>
}

class LocalPasswordDBStore(
    private val passwordDao : PasswordDao
): PasswordDBStore {
    override fun getList(): Flow<List<Password>> {
        return passwordDao.getAll()
    }

    override suspend fun add(password: Password): Long {
        return passwordDao.insert(password)
    }

    override suspend fun update(password: Password) {
        return passwordDao.update(password)
    }

    override suspend fun get(id: Int): Password? {
        return passwordDao.getById(id)
    }

    override suspend fun save(passwordInfo: PasswordInfo) {
        passwordDao.insert(passwordInfo.toPassword())
    }

    override suspend fun isEmpty(): Flow<Boolean> {
        return passwordDao.getAll().map { it.isEmpty() }
    }
}

fun PasswordInfo.toPassword(): Password {
    return Password(
        id = this.id,
        name = this.name,
        login = this.login,
        password = this.password,
        notes = this.notes
    )
} 
```

PasswordDao

```c
@Dao
abstract class PasswordDao : BaseDao<Password> {

    @Query("SELECT * FROM passwords")
    abstract fun getAll(): Flow<List<Password>>

    @Query("SELECT * FROM passwords WHERE id = :id")
    abstract suspend fun getById(id: Int): Password?
}
```

DataDiModule

```c
@Module
@InstallIn(SingletonComponent::class)
object DataDiModule {

    @Provides
    @Singleton
    fun provideDatabase(
        @ApplicationContext appContext: Context
    ): PlainTextDatabase {
        return Room.databaseBuilder(
            appContext,
            PlainTextDatabase::class.java,
            "plain_text_database"
        ).build()
    }

    @Provides
    @Singleton
    fun providePasswordDBStore(
        passwordDao: PasswordDao
    ): PasswordDBStore = LocalPasswordDBStore(passwordDao)

    @Provides
    @Singleton
    fun providePasswordDao(
        database: PlainTextDatabase
    ): PasswordDao{
        return database.passwordDao()
    }

    @Provides
	@Singleton
	fun provideDBSimulator(): dbSimulator = dbSimulator()
}
```


Adição do PasswordDBStore do ListViewModule
```c
@HiltViewModel
open class ListViewModel @Inject constructor (
    private val passwordDBStore: PasswordDBStore
) : ViewModel() {
    var listViewState by mutableStateOf(ListViewState(passwordList = emptyList()))
        private set

    init{
        viewModelScope.launch {
                //execute o metodo getList() do passwordDBStore e colete o resultado
                passwordDBStore.getList()
                    .collect { passwordList -> 
                        val mappedList = passwordList.map {password ->
                            PasswordInfo(
                                id = password.id,
                                name = password.name,
                                login = password.login,
                                password = password.password,
                                notes = password.notes
                            )
                        }
                        listViewState = listViewState.copy(
                            passwordList = mappedList,
                            isCollected = true
                        )
                    }
            }
        }

    fun savePassword(password: PasswordInfo){
        viewModelScope.launch {
            passwordDBStore.save(password)
        }
    }
} 
```

### Atividade 6.2 - List Navegação

Nesta atividade foi configurada a navegação para a interface de List, responsável por exibir a lista de senhas cadastradas.

Requisitos concluídos:

- Adicionadas as entradas correspondentes para a tela List no NavHost.
- Adicionado o objeto Screen.List na estrutura Screen.
- Criada a função navigateToList() no AppState.
- Implementada a tela ListView com Scaffold, TopBarComponent, FloatingActionButton (AddButton) e listagem de senhas.
- Configurado o clique em cada item da lista para navegar até EditList.

Adição no AppState:

fun navigateToList() {
    navController.navigate(Screen.List)
}

Entrada no NavHost (PlainTextApp):

composable<Screen.List> {
    val listViewModel: ListViewModel = hiltViewModel()
    ListView(
        viewModel = listViewModel,
        navigateBack = { appState.navController.popBackStack() },
        navigateToEdit = { password ->
            appState.navController.navigate(Screen.EditList(password))
        }
    )
}

Implementação da tela ListView:

@Composable
fun ListView(
    viewModel: ListViewModel = hiltViewModel(),
    navigateBack: () -> Unit,
    navigateToEdit: (PasswordInfo) -> Unit
) {
    val state = viewModel.listViewState

    Scaffold(
        topBar = {
            TopBarComponent(
                navigateToSettings = { /* ação para ir para settings */ },
                navigateToSensores = { /* ação para ir para sensores */ }
            )
        },
        floatingActionButton = {
            AddButton(onClick = { /* futuramente criar senha */ })
        }
    ) { innerPadding ->
        ListItemContent(
            modifier = Modifier.padding(innerPadding),
            listState = state,
            navigateToEdit = navigateToEdit
        )
    }
}
```

### ## # ### ## ### Atividade 7.1 - EditList Navegação 

Nesta atividade foi configurada a navegação entre a tela List e a tela EditList, permitindo abrir o editor de senhas tanto no modo de adição quanto de edição.

Requisitos concluídos:

- Adicionadas as entradas correspondentes para a tela EditList no NavHost.
- Criado o objeto Screen.EditList na estrutura Screen, agora recebendo PasswordInfo e title.
- Implementada a função navigateToEditList(password: PasswordInfo, title: String) no AppState.
- Configurado o botão + da tela List para chamar o EditList com o título "Adicionar nova senha".
- Configurado o clique em um item da lista para chamar o EditList com o título "Editar senha".
- Tela EditList ajustada para exibir dinamicamente o título conforme a origem da navegação.

Screen e AppState

@Serializable
data class EditList(
    val password: PasswordInfo,
    val title: String // <- novo parâmetro
) : Screen()

fun navigateToEditList(password: PasswordInfo, title: String) {
    navController.navigate(Screen.EditList(password, title))
}

PlainTextApp → entrada no NavHost

composable<Screen.EditList>(
    typeMap = mapOf(typeOf<PasswordInfo>() to parcelableType<PasswordInfo>())
) {
    val args = it.toRoute<Screen.EditList>()
    EditList(
        args,
        navigateBack = { appState.navController.popBackStack() },
        savePassword = { password -> Unit }
    )
}

Tela List → FAB e item da lista

// Botão +
AddButton(
    onClick = {
        navigateToEdit(
            PasswordInfo(0, "", "", "", ""),
            "Adicionar nova senha"
        )
    }
)

// Item da lista
Row(
    modifier = Modifier
        .clickable { navigateToEdit(password, "Editar senha") }
) { ... }

Tela EditList → exibição do título dinâmico

val password = args.password
val title = args.title

Text(
    text = title,
    fontSize = 24.sp,
    color = Color.Black,
    modifier = Modifier.padding(bottom = 16.dp)
)

Durante o desenvolvimento, inicialmente também foram mockados dados no ListViewModel para testes de navegação e edição. Porém, ao realizar o merge com a branch master, essa parte foi removida pois já havia sido implementada a integração com o PasswordDBStore.