게시물을 생성해보니 현재 시간보다 9시 전인 시간(UTC)이 생성 시간으로 저장이 되는 이슈를 발견했다.

![image](https://user-images.githubusercontent.com/58130501/142992398-b4e3c174-d736-4e79-bab6-b55daf5df787.png)

mysql과 connect를 할 때 timezone이 데이터베이스의 timezone을 따른다.

데이터베이스의 `system_time_zone`이 UTC로 되어있었다.

데이터베이스의 `global.time_zone`과 `session.time_zone`을 Asia/Seoul로 바꾸고,

`TypeOrmModuleOptions`의 속성인 `timezone`을 `'KST'`으로 설정하여 현재 한국 시간(KST)로 저장이 잘 되는 것을 확인했다. ('Z+09:00'도 되는 것을 확인함.)

하지만 서버를 시작하면 다음과 같은 경고 문구가 뜬다.

`Ignoring invalid timezone passed to Connection: KST. This is currently a warning, but in future versions of MySQL2, an error will be thrown if you pass an invalid configuration option to a Connection`

유효하지 않은 타임존이라고 인식되고, 지금은 경고수준이지만, mysql2의 추후 버전에서는 error를 던진다고 하는 것 같다.

`mysql2`에서 지원하지 않는 `timezone`의 속성을 사용해서 그런 것 같다. `'local', 'Z', '+/-HH:MM'` 이 세 가지의 형태로만 설정이 가능하다.

`KST`는 `UTC`보다 9시간 후이므로 '+09:00' 으로 설정했지만 여전히 9시간 전의 시간이 저장됐고, '+00:00' 으로 넣었더니 현재 시간으로 저장이 됐다.

추측이지만, `global.time_zone`과 `session.time_zone`이 Asia/Seoul 로 설정되어있어서 '+00:00'으로 해야하는 것 같다.
