원문: [Install MongoDB on macOS Sierra](https://gist.github.com/nrollr/9f523ae17ecdbb50311980503409aeb3)

## macOS Sierra에서 MongoDB 설치하기

이 프로시저는 macOS Sierra 10.12. 버전에서 [MongoDB](https://www.mongodb.org)를 [Homebrew](http://brew.sh)를 사용하여 설치하는 방법을 다룹니다.
  
공식 MongoDB 설치문서: [MongoDB Install Document](https://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/) 

### Homebrew 설치하기

* Homebrew를 설치하는 것은 간단합니다. Terminal을 열고 다음 명령어를 복사하여 입력하세요. :
~~~
$  /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
~~~

### MongoDB 설치하기

설치하기 전에 Homebrew에 올라와 있는 MongoDB의 버전을 확인해 봅시다.

* 다음 명령어를 입력해 봅니다. : 
~~~
$ brew info mongodb
~~~
* 그럼 가장 상단위에 등록됨 MongoDB의 가장 높은 버전이 보입니다. : 
~~~
**mongodb: stable [version] (bottled)**
~~~

MongoDB 설치를 위해 다음 명령어를 입력합니다. : 
~~~
$ brew install mongodb
~~~

### 추가적인 설정

추가적인 설정은 [원문](https://gist.github.com/nrollr/9f523ae17ecdbb50311980503409aeb3)을 확인하시기 바랍니다.