# FAQ
[Como fazer a rota de login?](#Login)
# First Steps
1. [Virtual env em python.](https://www.youtube.com/watch?v=naGF7EIUFp0)
2. [Introdução ao Poetry.](https://www.youtube.com/watch?v=ZOSWdktsKf0&t=4760s)
	1. [Documentação do poetry.](https://python-poetry.org/docs/)  - **Recomendo demais baixar o poetry com pipx**
3. [Documentação do Django.](https://docs.djangoproject.com/en/5.0/intro/tutorial01/) - (ler só a parte de instalação do Django).
4. [Artigo de como inicializar um projeto com Django e Poetry.](https://builtwithdjango.com/blog/basic-django-setup)
5. Completar o ['Writting your first app'.](https://docs.djangoproject.com/en/5.0/intro/tutorial01/) 

# Passos gerais
- [ ] Getting Started
- [ ] Reunião de overview com o gguedes
# Módulos que faremos
- [ ] Back-end framework (Use django)- 1
	- [ ] ServerSide Pong  (ALMOST FREE) - 1
	- [ ] Use Postgres - 0.5
	- [ ] i18n (Multiple Language Support) (TBD) - 0.5
	- [ ] Browser Compatibility (FREE) - 0.5
	- [ ] Cybersec 2FA and JWT (TBD) - 1
- [ ] Standard User Manegement - 1
	- [ ] Users can subscribe to the website in a secure way. 
	- [ ] Registered users can log in in a secure way.
	- [ ] Users can select a unique display name to play the tournaments.
	- [ ] Users can update their information.
	- [ ] Users can upload an avatar, with a default option if none is provided.
	- [ ] Users can add others as friends and view their online status.
	- [ ] User profiles display stats, such as wins and losses.
	- [ ] Each user has a Match History including 1v1 games, dates, and relevant details, accessible to logged-in users
- [ ] Front-end
	- [ ] Bootstrap toolkit - 0.5
- [ ] Devops  -> 1.5
- [ ] LiveChat (IF WE WANT TO) - 1
--- Total é de 8.5 --- 
## FAQ 
- [Diagrama do db](https://dbdiagram.io/d/Transcendence-66aa3b0f8b4bb5230edc1204)

# Fluxos gerais

## Login
Vamos usar o mecanismo padrào de auth do Django.
- [Documentação de Class based views](https://ccbv.co.uk/)
- [Criando nossa classe de Usuário](https://docs.djangoproject.com/en/5.0/topics/auth/customizing/#substituting-a-custom-user-model)
- [Documentação da ClassView de login](https://docs.djangoproject.com/en/5.0/topics/auth/default/#django.contrib.auth.views.LoginView)
- [Tutorial indiano](https://www.youtube.com/watch?v=1UvTNMH7zDo&t=792s)
- [Tutorial com class view](https://www.pythontutorial.net/django-tutorial/django-loginview/)
- [Login/setup de postgres](https://www.youtube.com/watch?v=WuyKxdLcw3w)
- [Documentação das Class Based Views](https://docs.djangoproject.com/en/5.0/topics/auth/default/#django.contrib.auth.forms.BaseUserCreationForm)
- [Documentação Class based Forms](https://docs.djangoproject.com/en/5.0/topics/class-based-views/generic-editing/)
	- [Documentação dos campos de form](https://docs.djangoproject.com/en/5.0/ref/forms/fields/)

##### Mudança de info do usuário
- Tem essa página aqui com a documentação dos campos de formulário custom tipo o UsernameField: https://github.com/django/django/blob/main/django/contrib/auth/forms.py


---

- [ ] Dar uma olhada em como fazer uma classe de usuário a partir da BaseAbstractUser sem perder as funcionalidades do django.
	https://stackoverflow.com/questions/65757187/how-to-customize-login-form-to-be-users-email-instead-of-users-username
	https://www.pythontutorial.net/django-tutorial/django-loginview/
- [ ] Dar uma olhada em como fazer a classe que vai ser o AuthorizationForm em cima desse usuário custom

## i18n
### Passo a Passo
- [ ] Colocar, no settings.py do projeto, em 'MIDDLEWARE', o item 'django.middleware.locale.LocaleMiddleware'.
- [ ] Dentro de cada app, crie uma pasta chamada `locale`
- [ ] Colocar a tag `{% load i18n %}` no topo de **todos** os templates (até no base.html)
- [ ] No lugar das frases que você quer fazer a internacionalização, substitua-as pela tag `{% trans 'nomeDoTextoQueVaiSerTraduzido' %}`
- [ ] Vá para a raiz do projeto e rode o `./manage.py makemessages -l <lingua_que_vc_vai_traduzir_para 'ex: pt_BR'>`
- [ ] Vá nas pastas `locale` de cada app, nas subpastas de cada língua e modifique somente o arquivo `.po`
- [ ] Após traduzir tudo, volte na raiz do projeto e rode o comando `./manage.py compilemessages`
* Ao alterar e/ou adicionar alguma tag, rode os comandos `makemessages` e o `compilemessages` de novo
### Links de Documentação
- [Documentação oficial de Tradução no django](https://docs.djangoproject.com/en/5.0/topics/i18n/translation/#translation)
- [Tutorial em PT-BR (Cobre como fazer tradução de campos das models)](https://andre23arruda.medium.com/translate-em-sua-aplica%C3%A7%C3%A3o-django-3dfe0054f303)
- [Guia rápido em ING](https://phrase.com/blog/posts/quick-guide-django-i18n/)

## Websocket e Channels
Para utilizar websockets nós temos que transformar a nossa aplicação em async, ou seja, devemos usar um ASGI invés de um WSGI.
### Links de Documentação
- [Getting started ASGI e Channels](https://channels.readthedocs.io/en/stable/introduction.html)

## Ao alterar as models
1. Criar as migrations
```sh
./manage.py makemigrations <nome_do_app_que_vc_mudou>
``` 
2. (opcional) printar as migrations para o stdout para verificar 
```sh
./manage.py sqlmigrate <nome_do_app_que_vc_mudou> <numero_da_migration>
``` 
3. 
```sh
./manage.py migrate
``` 

## Queries
Documentação oficial das opções de query: https://docs.djangoproject.com/en/5.0/topics/db/queries/#field-lookups

## Criar uma nova view
Usando como exemplo a criação de uma View de classe chamada `NovaView` em um app chamado `NovoApp`
1. Tenha certeza que o app está listado no `INSTALLED_APPS` do settings.py do seu projeto principal. por ex:
```python
INSTALLED_APPS = [
	# ... #
    'NovoApp.apps.NovoAppConfig',
	# ... #
]
``` 

2. Crie a classe `NovaView` no arquivo `views.py` na pasta do app `NovoApp`. Por ex:
```python
class NovaView(TemplateView):
    template_name = "<caminho_até_o_arquivo_html_a_partir_da_pasta_templates>"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["number"] = str(random.random())
        return context
```
Sendo que o `<caminho_até_o_arquivo_hmtl>` é pesquisado de acordo com essas configurações da variável `TEMPLATES` no `settings.py` da sua aplicação inteira:
```python
'DIRS': [str(BASE_DIR.joinpath('templates'))], # Lista de diretórios onde o Django procura por templates.
'APP_DIRS': True, # O Django vai procurar também nas pastas 'templates' de cada diretório de app, caso essa pasta exista
```
* Obs: É uma boa prática você criar uma pasta templates/<nome_do_seu_app> dentro da pasta do seu app, de modo que fique <nome_do_seu_app>/templates/<nome_do_seu_app> para evitar conflito de nome na hora da engine do django procurar os templates

3. Vá no arquivo `urls.py` do seu app e faça a configuração correta. Ex:
```python
app_name = "NovoApp"
urlpatterns = [
	# ... #
    path("<path_que_quiser_dar>", NovaView.as_view(), name="<nome_que_você_quiser_dar_para_a_página>"),
	# ... #
]
```
4. Vá no `urls.py` da sua aplicação principal e verifique se o seu app está incluso lá! Ex:
```python
urlpatterns = [
    path('admin/', admin.site.urls),
	# ... #
    path('<prefixo_de_url_que_vou_querer_pras_rotas_do_NovoApp>/', include('NovoApp.urls')),
	# ... #
]
```

Isso tudo deve fazer não só com que funcione,  mas permitirá que use essa url em templates. Ex:
```python
<li> <a href = "{% url '<nome que está na variável 'app_name' do terceiro passo>:<nome que você colocou no 'name' como parâmetro para a função 'path' no terceiro passo>' %}">Ir para a página que configurei agora no NovoApp</a></li>
```