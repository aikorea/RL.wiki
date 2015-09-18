### 환경구성
- PC  
다음 주소에서 다운받는다.  
<http://mamedev.org/release.php>

- Mac  
    1. 레파지토리 클론한다.  
    `> git clone https://github.com/mamedev/mame`
    2. SDL2 라이브러리를 아래 링크에서 SDL2-xxx.dmg를 다운로드한다.  
<https://www.libsdl.org/download-2.0.php>
    3. SDL2-xxx.dmg에서 SDL2.framework를 $(HOME)/Library/Frameworks로 복사  
    4. $(MAME)/makefile을 편집   
`SDL_FRAMEWORK_PATH = $(HOME)/Library/Frameworks`
    5. mame64 실행파일을 빌드한다.   
`>make`

### Strikers II 롬
- <http://doperoms.com/roms/mame/s1945ii.zip.html/689168/S1945ii.zip.html>
- $(MAME)/roms/s1945ii.zip으로 복사

### 실행 
- 기본 실행   
`>./mame64`
- 속도 옵션. Default는 1.0이다. 4배속으로 실행하는 예   
`>./mame64 -speed 4`
- rom을 지정해서 실행.   
`>./mame64 s1945ii`
- 터미널 창에서 lua를 사용할 수 있도록.   
`>./mame64 -command`
- 디버그 모드로 실행   
`>./mame64 -debug `
 


