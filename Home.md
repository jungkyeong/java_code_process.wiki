본 CR에서는 순수한 자바만




### 사용 cmd

####  JNI 변환

1. SampleRand.cpp 코드 jni 형태로 제작
2. SampleRand.java 제작
3. include 폴더 생성
3. 컴파일 실행  
javac -h include SampleRand.java

* 4. 공유 라이브러리 빌드.
* g++ -fPIC -I${JAVA_HOME}/include -I${JAVA_HOME}/include/linux -I./include -shared -o libsamplerand.so SampleRand.cpp -lssl -lcrypto

* 만약 jni.h이 인식되지 않으면 환경 변수를 등록해야 함
* export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
* echo $JAVA_HOME

#### JAR 변환

* JAR 생성
* jar cvf SampleRand.jar SampleRand.class

* JAR 실행 
* java -Djava.library.path=. -cp SampleRand.jar SampleRand

* (maven 컴파일 시, java class 파일은 target/classes/ 경로에 있음)

* 아니면 Maven에서 실행 mvn package


#### Maven 실행
* compile: mvn compile
* test 폴더 컴파일: mvn clean test-compile
* test: mvn test
* run: mvn exec:java
* clean: mvn clean
* jar build: mvn package




