# DEZSYS_GK72_DATAWAREHOUSE_GRPC
Link to Github repository: https://github.com/ThomasMicheler/DEZSYS_GK_HELLOWORLD_GRPC.git 

This lesson introduces the Remote Procedure Technology (RPC). 

## Introduction

This exercise is intended to demonstrate the functionality and implementation of Remote Procedure Call (RPC) technology using the Open Source High Performance gRPC Framework **gRPC Frameworks** (https://grpc.io). It shows that this framework can be used to develop a middleware system for connecting several services developed with different programming languages.

Document all individual implementation steps and any problems that arise in a log (Markdown). Create a GITHUB repository for this project and add the link to it in the comments.

## Assessment

*  Group size: 1 Person
*  Result by protocol and delivery meeting (in English)
*  Requirements **Grundlagen**
   *  Answer the questions below about the gRPC framework
   *  Use one of the tutorials listed under "Links & Further Resources" to create a simple HelloWorld application using the gRPC framework  
   * Create first the Proto-file where you define your gRPC Service and its data structures
   * Implement a gRPC server and gRPC client in a programming language of your choice
   * Document each single development step in your protocol and describe the most important code snippets in few sentences. Furthermore, the output of the application and any problems that occur should be documented in submission document.
*  Requirements **Erweiterte Grundlagen**
   *  Customize the service so that a simple DataWarehouse record (see exercise MidEng 7.1) can be transferred
   *  Document which parts of the program need to be adapted
*  Extend Requirements **Vertiefung**
   * Develop the DataWarehouse client in another programming language
   * Document the new DataWarehouse client

## Questions

* What is gRPC and why does it work accross languages and platforms?

gRPC ist ein RPC Protokoll, RPC Protokolle erlauben das der Client Methoden vom Server aufrufen kann, als wären diese Methoden lokal.
Es ist das zweit meißtgenützte RPC Protokoll neben REST/JSON.

Im Vergleich zu REST/JSON verwendet gRPC standardsgemäß Protobuffers, wird über HTTP/2 übertragen
Protobuffers erlauben gRPC auf vielen Sprachen und Platformen zu rennen. Da Protobuffers ein Sprachen neutralles Schema ist, welches in andere Sprachen kompiliert werden kann.


* Describe the RPC life cycle starting with the RPC client?
 
Der RPC Lebens Zyklus beschreibt die Ablaufe eines Aufrufs von von client auf server. (Umfasst nicht den Verbindungsaufbau Server mit Client)

Dabei folgt es folgender Prozesse:
1. der Client ruft eine Methode des Servers = Stub-Methode auf
2. 
   - Daten serialsiert = übertragungsmedium
   - eine RPC Nachricht wird aufgebaut mit zusätzlichen Informationen: Zeitlimit, Methodenname u. Metadaten 
   - Daten werden über das Transportprotokoll(HTTP2) an den Server geschickt

3. 
   - Der Server empfängt die RPC‑Nachricht.

   - Er erkennt anhand des Methodennamens den zuständigen Service/Handler.

   - Die Nutzdaten werden deserialisiert und in ein Request‑Objekt auf Serverseite umgewandelt.

4.
   - Die eigentliche Server‑Methode wird mit diesem Request‑Objekt aufgerufen.

   - Sie erzeugt ein Response‑Objekt oder einen Fehler 

5. 
   - Das Response‑Objekt wird serialisiert.

   - Der Server baut daraus die Antwort‑RPC‑Nachricht inkl. Status und optionalen Metadaten.

   - Diese Nachricht wird über denselben HTTP/2‑Stream an den Client zurückgesendet.

6.
   - Der Client empfängt die Antwort‑Nachricht und deserialisiert sie in ein Response‑Objekt.

   - Er prüft den Status und gibt das Ergebnis an den Anwendungscode zurück bzw. löst einen Fehler aus.

   - Der RPC‑Call ist damit beendet; der zugrunde liegende Channel/Verbindung kann für weitere RPCs weiterverwendet oder später geschlossen werden.

- Unary RPC
  Eine Request‑Nachricht, eine Response‑Nachricht
- Server streaming RPC
  Eine Request‑Nachricht, der Server sendet mehrere Nachrichten im Stream, dann Status und fertig.
- Client streaming RPC
  Client sendet mehrere Nachrichten im Stream, schließt den Stream, Server antwortet mit genau einer Nachricht + Status.
- Bidirectional streaming RPC




* Describe the workflow of Protocol Buffers?
1. ein Schema wird geschrieben in einem `.proto` file. 
2. Mit dem Compiler protoc entweder manuell wird in der verwendeten Sprache Code generiert, oder mit einem Script/gradle
diese Objekte können dann in der Sprache aufgerufen werden



* What are the benefits of using protocol buffers?

Kompakt und Schnell
Sprach- und plattformneutral
Stark typisiert
Automatisch generierter Code

* When is the use of protocol not recommended?
inspectable human‑readable data
Riesige Datensätze
Webpages

* List 3 different data types that can be used with protocol buffers?

1. int32
2. string 
3. bool


## Arbeitsaufgabe


1. Aufbau der Kommunikation mit gRPC
Das Proton File stellt die zentrale Verbindung zwischen Client und Server her:
```aiignore
syntax = "proto3";

service HelloWorldService {
  rpc hello(HelloRequest) returns (HelloResponse) {}
}

message HelloRequest {
  string firstname = 1;
  string lastname = 2;
}

message HelloResponse {
  string text = 1;
}
```

Es stellt folgende Klassen für den Java als auch den Python Client her:

HelloWorldService: RPC‑Dienst mit Methode hello.

HelloRequest: die Daten, die der Client an den Server sendet.

HelloResponse: die Antwort, die der Server zurückgibt

Dabei werden Setter und Getter für die Variabeln erstellt und eine
Abstrakte Methode ,die dem Client sie zu verfügung stellt, aber überschrieben wird für die eigentliche Logik 

2. Server (Java)

Der Server startet auf Port 50051 und registriert die Implementierung des Dienstes.

```java
server = ServerBuilder.forPort(PORT)
.addService(new HelloWorldServiceImpl())
.build()
.start();
```

Die Implementierung (HelloWorldServiceImpl) überschreibt die Methode hello

```java
public void hello(Hello.HelloRequest request, StreamObserver<Hello.HelloResponse> responseObserver) {
String text = "Hello World, " + request.getFirstname() + " " + request.getLastname();
Hello.HelloResponse response = Hello.HelloResponse.newBuilder().setText(text).build();

    responseObserver.onNext(response);
    responseObserver.onCompleted();
}
```

Ablauf:

    Der Server empfängt die Anfrage.

    Er liest firstname und lastname.

    Er erstellt die Antwortnachricht.

    Er sendet sie zurück an den Client.

3. Java-Client

Der Java‑Client baut eine Verbindung („Channel“) zum Server auf:

```java
ManagedChannel channel = ManagedChannelBuilder
.forAddress("localhost", 50051)
.usePlaintext()
.build();
```

Dann erzeugt er ein Stub‑Objekt:

```java
HelloWorldServiceGrpc.HelloWorldServiceBlockingStub stub = HelloWorldServiceGrpc.newBlockingStub(channel);
```

Damit kann der Client nun den entfernten Dienst aufrufen:

```java
Hello.HelloResponse helloResponse = stub.hello(
Hello.HelloRequest.newBuilder()
.setFirstname(firstname)
.setLastname(lastname)
.build()
);
System.out.println(helloResponse.getText());
```

4. Python-Client

Der Python‑Client funktioniert analog, verwendet aber die vom .proto‑Compiler generierten Module hello_pb2 und hello_pb2_grpc.

```python
with grpc.insecure_channel("localhost:50051") as channel:
stub = hello_pb2_grpc.HelloWorldServiceStub(channel)
request = hello_pb2.HelloRequest(firstname="Max", lastname="Mustermann")
response = stub.hello(request)
print(response.text)
```





## Links & Further Resources

* https://grpc.io/ 
* https://grpc.io/docs/languages/java/quickstart/  
* https://yidongnan.github.io/grpc-spring-boot-starter/en/  
* https://blog.shiftasia.com/introduction-grpc-and-implement-with-spring-boot/  
* https://www.baeldung.com/grpc-introduction 
* https://intuting.medium.com/implement-grpc-service-using-java-gradle-7a54258b60b8
* Find my HelloWorld source files here: https://elearning.tgm.ac.at/mod/resource/view.php?id=188440
* Intro Video (5min): https://grpc.io/docs/what-is-grpc/introduction
* Intro Video (15min): https://grpc.io/docs/what-is-grpc
* Youtube: https://www.youtube.com/watch?v=QX2AAY_hAQI
