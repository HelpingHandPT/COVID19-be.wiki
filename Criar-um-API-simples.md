# Criar um API simples

Nesta página vamos aplicar informação presente na página [Django REST Framework](https://github.com/HelpingHandPT/COVID19-be/wiki/Django-REST-Framework) para criar um **API para Reserva de Voos**.

O objetivo deste API é permitir que os passageiros encontrem voos e reservem os mesmos. Para isso precisamos de criar três modelos (`Flight`, `Passenger` e `Reservation`), com respetivos serializers e toda a informação necessária. Posteriormente iremos criar funcionalidades `findFlights` e `bookFlight`.

## Setup do Software

Vamos assumir que os passos presentes na página [Configurar e Correr o Projecto](https://github.com/HelpingHandPT/COVID19-be/wiki/Configurar-e-Correr-o-Projecto) foram seguidos e já temos um ambiente virtual com Django.

_Nota_: os passos aqui presentes foram criados numa máquina com Windows.


###  Instalar MySQL e MySQL Workbench

1. Fazer o download do MySQL Server.

Vai à [página de downloads do MySQL]( https://dev.mysql.com/downloads/mysql/). Faz o download do MySQL Community Server e há um botão Go to Download Page > para o instalar Windows (x86, 32 & 64 bits). Nessa página que aparece, veremos Windows (x86, 32-bit) MSI Installer. Clicamos no respetivo botão de Download seremos perguntados se queremos fazer Login ou Sign Up. Esse passo pode ser ignorado clicando na ligação presente no final da página que diz: No thanks, just start my download.

2. Instalar MySQL Server

Clicando no ficheiro .msi basta seguir os passos. Após a licensa, o primeiro passos será escolher se queremos instalar a versão 32-bits ou 64-bits do MySQL Server.

Atenção que quando pedirem para escolher os produtos e funcionalidades que queremos instalar, optem por, pelo menos, MySQL Server, MySQL Workbench, MySQL Notifier, MySQL Connectors. Posteriormente, podemos ter de instalar requerimentos em falta clicando sobre um e depois no botão Execute (repetir para todos se forem mais do que um em falta).

Nota: Se não gostam do MySQL Workbench, sugiro o cliente [HeidiSQL](https://www.heidisql.com/). A instalação é direta.

### Instalar python mysqlclient

Este Python interface para MySQL permitirá que nos conectemos a uma base de dados MySQL. Esta instalação pode não ser necessária se o ficheiro `requirements.txt` instalou por nós. Caso contrário, uma vez dentro do ambiente virtual (se não entenderem esta referência, ler página [Configurar e Correr o Projecto](https://github.com/HelpingHandPT/COVID19-be/wiki/Configurar-e-Correr-o-Projecto)), a instalação do [mysqlclient](https://pypi.org/project/mysqlclient/) é direta, basta usar o seguinte comando

    pip install mysqlclient

### Instalar Django REST Framework

Django REST Framework é um kit de ferramentas poderoso e flexível para criar Web APIs. Esta instalação pode não ser necessária se o ficheiro `requirements.txt` instalou por nós. Caso contrário, uma vez dentro do ambiente virtual (se não entenderem esta referência, ler página [Configurar e Correr o Projecto](https://github.com/HelpingHandPT/COVID19-be/wiki/Configurar-e-Correr-o-Projecto)), a instalação do [djangorestframework](https://pypi.org/project/djangorestframework/) é direta, basta usar o seguinte comando

    pip install djangorestframework

###  Instalar Postman

Para instalar a aplicação Postman, basta ir até [aqui](https://www.postman.com/downloads/) e selecionar a versão que precisamos com base no OS do dispositivo que estamos a utilizar. Ainda que seja um ambiente completo para desenvolvimento de APIs, nós vamos usar apenas para testar o nosso RESTful API.


## Criar o projeto

1.	Criar um projeto. Chamei de wikiHelpingHand.

        (venv) PS C:\djangorest> django-admin startproject wikiHelpingHand

2.	Criar uma aplicação. Chamei de flightApp.

        (venv) PS C:\djangorest\wikiHelpingHand> python manage.py startapp flightApp

3.	Ir a C:/djangorest/wikiHelpingHand/wikiHelpingHand/settings.py para adicionar as APPS.

		INSTALLED_APPS = [
			'django.contrib.admin',
			'django.contrib.auth',
			'django.contrib.contenttypes',
			'django.contrib.sessions',
			'django.contrib.messages',
			'django.contrib.staticfiles',
			'rest_framework',
			'flightApp'
		]
	
4.	No mesmo ficheiro, configuremos o acesso à BD.

		DATABASES = {
			'default': {
				'ENGINE': 'django.db.backends.mysql', 
				'NAME': 'wikiHelpingHand',
				'USER': 'root',
				'PASSWORD': '', # No meu caso não coloquei password
				'HOST': 'localhost',   # Ou um IP onde a BD está alojada
				'PORT': '3306',
			}
		}


## Criar os modelos

Dentro da app C:/djangorest/wikiHelpingHand/flightApp/models.py, criemos os modelos da seguinte forma

	from django.db import models

	# Create your models here.

	class Flight(models.Model):
		flightNumber=models.CharField(max_length=10)
		operatingAirlines=models.CharField(max_length=20)
		departureCity=models.CharField(max_length=20)
		arrivalCity=models.CharField(max_length=20)
		dateOfDeparture=models.DateField()
		estimatedTimeOfDeparture=models.TimeField()

	class Passenger(models.Model):
		firstName = models.CharField(max_length=20)
		lastName = models.CharField(max_length=20)
		middleName = models.CharField(max_length=20)
		email = models.CharField(max_length=20)
		phone = models.CharField(max_length=10)

	class Reservation(models.Model): # Este modelo tem relação com os anteriores.
		flight = models.OneToOneField(Flight,on_delete=models.CASCADE) # CASCADE significa que se um flight é apagado, essa reserva também deve ser apagada.
		passenger = models.OneToOneField(Passenger,on_delete=models.CASCADE)


## Criar os serializers

Criar dentro da app C:/djangorest/wikiHelpingHand/flightApp/ um ficheiro de nome serializers.py. Dentro desse ficheiro, começamos por importar os serializers e os modelos. Criar uma class para cada serializer que extende [ModelSerializer](https://www.django-rest-framework.org/api-guide/serializers/#modelserializer) e, dentro da mesma, definimos uma class Meta.

	from rest_framework import serializers
	from flightApp.models import Flight,Passenger,Reservation

	class FlightSerializer(serializers.ModelSerializer):
		class Meta:
			model = Flight
			fields='__all__' # Ao usar __all__ significa que queremos usar todos os campos do modelo
							 # Se quisermos só alguns podemos usar fields=['flightNumber','operatingAirlines','departureCity']

	class PassengerSerializer(serializers.ModelSerializer):
		class Meta:
			model = Passenger
			fields='__all__'

	class ReservationSerializer(serializers.ModelSerializer):
		class Meta:
			model = Reservation
			fields='__all__'


## Criar ViewSets

TODO

## Configurar o Router

TODO

## Migrações

TODO

## Primeira fase de testes

TODO

## Implementar o endpoint findFlights

TODO

## Testar findFlights

TODO

## Implementar o endpoint bookFlight

TODO

## Testar bookFlight

TODO