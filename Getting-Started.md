Siga os passos abaixo para que seja possível executar o projeto corretamente.

1.Abra o console (CMD)

2.Execute o comando: <pre>$ git clone https://github.com/ZenCoderz/BlueBank.git</pre>

3.Execute o comando: <pre>$ cd bluebank</pre>

4.Altere os valores do arquivo application.properties, coloque o profile como `dev`

5.Altere a url do Banco de dados da application-dev.properties

6.Altere a url do Banco de dados da application-test.properties

7.Execute o comando: <pre>$ mvn clean install</pre>

8.Execute o comando: <pre>$ ./mvnw spring-boot:run</pre>

9.Depois de iniciado, poderá acessar pela URL <a href="http://localhost:8080/api/swagger-ui/index.html?configUrl=/api/v3/api-docs/swagger-config#/">Bluebank</a>