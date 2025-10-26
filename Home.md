1)Unit test coverage with Integration testing get it by mvn clean verify using jacoco plugin
<img width="1126" height="347" alt="image" src="https://github.com/user-attachments/assets/0b04fb29-96d5-4ee4-8aa9-dc3f9febfced" />


2)Sequence diagram  Get it from project src/main/plantuml/SequenceDiagram.svg
<img width="2198" height="1282" alt="SequenceDiagram" src="https://github.com/user-attachments/assets/ed809884-b6c4-44e8-82dd-02119750a919" />


 
3)Class diagram  Get it from project src/main/plantuml/ClassDiagram.svg
 
4)How to Run Application:
1)Get postman or any Browser is fine too

To test tokenBucket Algo hit http://localhost:8082/api/limit?type=TOKEN_BUCKET
To test SlideWindowLog per User hit
For User1: http://localhost:8082/api/limit?type=SLIDING_WINDOW_LOG_USER&key=userid1
Here for user2 :http://localhost:8082/api/limit?type=SLIDING_WINDOW_LOG_USER&key=userid2

 
5) RateLimit ideal solution  : in current project redit and rulecache is not implemented.
Ratelimit service can be scaled horizontally, Queue is global.
 

<img width="1134" height="693" alt="image" src="https://github.com/user-attachments/assets/7ec0de1c-b6d4-4949-9e00-9a2bb6af9eb9" />



