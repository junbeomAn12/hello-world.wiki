# Java 간단한 개발 환경 구축
## java sdk 다운로드
1. 구글에서 java sdk download를 치고 다운로드 페이지로 들어간다.
2. 컴퓨터 운영체제에 맞게 설치 파일을 다운로드한다.
3. 설치한다.

## eclipse(통합개발환경) 다운로드
1. 구글에서 eclipse download를 치고 다운로드 페이지로 들어간다.
2. ide for java developers 와 ide for java ee developers 가 있는데 둘의 차이는 전자는 간단한 개발용, 후자는 큰 웹 개발용이다.
3. 설치한다.

## eclipse 개발 환경 구축 
1. 처음 eclipse를 깔게되면 jre라는 간단한 자바프로그램 실행용 환경이 셋팅된다. 그래서 개발을 하려면 환경을 jdk로 바꾸어야한다.
> 바꾸는 법  
* window 탭 -> preferences -> java -> installed JREs -> add -> standard VM -> directory -> jdk 가 설치된 폴더(아까 처음에 jdk 설치할때 정한 path)

2. 인코딩 세팅도 바꿔 주어야한다. 기본셋팅이 ms용 인코딩 설정이라 다른 곳에서 깨질 수 있다.
> 바꾸는 법
* window -> preferences -> general -> workspaces -> text file encoding 을 'utf-8' 로 바꾼다.
* 여기서 컴파일시 자동저장 기능도 켤 수 있다.
* 코딩 컨벤션도 지정가능!

## 프로젝트 만들어 클래스 만들기
1. package explorer에서 우클릭, new 탭에서 project를 클릭하여 hello world라는 이름의 프로젝트를 만든다.
2. 그 후 프로젝트명 우클릭하여 new 탭에서 class 를 만든다. 그럼
```
public class helloman {

}
``` 
이와 같이 만들어진다.
3. 여기서 중요한건 클래스안에 메인 메소드가 있어야 컴파일이 된다. 메인 메소드는 다음과 같이 구성된다.
```
public static void main(String[] arguments) {
   System.out.println("helloworld!!!!"); // 예시
}
```

## git 과 eclipse 연동하기(javascript 처럼 커맨드로 할 수 있는지 모르겠음)
1. 프로젝트명 우클릭 후 team -> share project -> Use or create ~~~ 체크 박스 체크 -> create repository 후 finish 하면 git init 완료
2. package explorer에서 프로젝트명 우클릭. team 탭에서 add to index클릭 (git add 와 같은기능, 처음에만 하는 것같음)
> 자신이 만든 github repo 주소 설정 및 username, password 입력이 필요함(처음에만)
3. 다시 한번 프로젝트명 우클릭. team 탭에서 commit 클릭 (git commit 과 같은기능. 커밋 메시지 적어주어야함)
> ctrl + shift + 3(#)을 누르면 git staging 을 바로 켤 수 있음. 혹은 shift alt q q 누르면 여러 커맨드중 git staging 검색가능.  
4. 화면아래 git staging 에서 push and commit 하면 githug repo에 변경사항 올라감.




