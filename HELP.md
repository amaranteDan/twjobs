# Getting Started

### Reference Documentation
For further reference, please consider the following sections:

* [Official Apache Maven documentation](https://maven.apache.org/guides/index.html)
* [Spring Boot Maven Plugin Reference Guide](https://docs.spring.io/spring-boot/4.0.3/maven-plugin)
* [Create an OCI image](https://docs.spring.io/spring-boot/4.0.3/maven-plugin/build-image.html)
* [Spring Web](https://docs.spring.io/spring-boot/4.0.3/reference/web/servlet.html)
* [Spring Data JPA](https://docs.spring.io/spring-boot/4.0.3/reference/data/sql.html#data.sql.jpa-and-spring-data)
* [Validation](https://docs.spring.io/spring-boot/4.0.3/reference/io/validation.html)
* [Spring Boot DevTools](https://docs.spring.io/spring-boot/4.0.3/reference/using/devtools.html)

### Guides
The following guides illustrate how to use some features concretely:

* [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
* [Serving Web Content with Spring MVC](https://spring.io/guides/gs/serving-web-content/)
* [Building REST services with Spring](https://spring.io/guides/tutorials/rest/)
* [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* [Accessing data with MySQL](https://spring.io/guides/gs/accessing-data-mysql/)
* [Validation](https://spring.io/guides/gs/validating-form-input/)

### Maven Parent overrides

Due to Maven's design, elements are inherited from the parent POM to the project POM.
While most of the inheritance is fine, it also inherits unwanted elements like `<license>` and `<developers>` from the parent.
To prevent this, the project POM contains empty overrides for these elements.
If you manually switch to a different parent and actually want the inheritance, you need to remove those overrides.

### Dependecies must be here
The following guides illustrate how to use some features concretely: pom.xml


* [Spring Initializer]
* [Versão mais recente "21"]
* [Linguagem - Java]
* [Group Id: br.com.treinaweb]
* [Artifact id: twjobs]
* [Metodo de empacotamento - Jar]
* [Spring Web]
* [MYSQL Driver]
* [Spring Data JPA]
* [Validadtion  bean]
* [Hot reload - spring dev tools]
* [Facilitar a escrita de codigo - lombok]

## Running the project

```bash
mvn spring-boot:run
```

Aí está o culpado! Temos dois problemas aqui:

1. **Versão errada:** O seu terminal está rodando o Java **11**, mas o seu projeto exige o **21**.
2. **JDK incompleto:** Você tem o *JRE* (ambiente de execução), mas não tem o *JDK* (kit de desenvolvimento, que inclui o `javac`). Sem o `javac`, o Maven não consegue compilar nada.

Como você está no **Ubuntu 22.04**, a solução é direta pelo terminal.

### O Passo a Passo para Resolver:

Execute os seguintes comandos:

**1. Instale o JDK 21:**

```bash
sudo apt update
sudo apt install openjdk-21-jdk

```

**2. Configure o Java 21 como padrão:**
Caso você tenha mais de uma versão instalada, force o sistema a usar a 21:

```bash
sudo update-alternatives --config java

```

*(Digite o número correspondente à versão 21 e aperte Enter).*

Faça o mesmo para o compilador:

```bash
sudo update-alternatives --config javac

```

---

### Verificação Final

Após instalar, rode novamente:

```bash
java -version
javac -version

```

Ambos devem retornar a versão **21**.

### Por que isso aconteceu?

O Spring Boot 3.x exige no mínimo o Java 17, mas projetos gerados recentemente no *Spring Initializr* costumam vir configurados para o **Java 21** por padrão. Como você estava no Java 11, o Maven tentava usar recursos que seu sistema nem conhecia.

**Depois de rodar os comandos acima, tente executar o `mvn spring-boot:run` de novo. Quer que eu te ajude a configurar as variáveis de ambiente caso o erro persista?**

# Truncate database

```bash
mysql -u seu_usuario -p -e "DROP DATABASE twjobs;
```

## Application properties
- set the configurations in the application.properties file

## Clean the cache
- clean the cache to avoid any issues

```bash
mvn clean install -U
```
