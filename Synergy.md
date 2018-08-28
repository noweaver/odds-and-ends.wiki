Synergy 프로그램을 통해 키보드 마우스를 공유해서 사용중인데

일부 클라이언트 PC에서 한/영 전환이 안될때 해결 방법이다.

 

 

1. Registry Editor 실행
2. \HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\i8042prt\Parameters
3. LayerDriverKOR (REG_SZ 타입) 항목 : KBD101A.DLL -> KBD101C.DLL로 변경
4. 재부팅

 

또는

 

1. 제어판 -> 키보드 -> 하드웨어 -> 속성

2. 드라이버 -> 드라이버 업데이트 -> 컴퓨터에서 드라이버 소프트웨어 찾아보기

3. 컴퓨터의 장치 드라이버 목록에서 직접 선택 -> 호환 가능한 하드웨어 표시 uncheck

4. 표준키보드 -> PC/AT 101키 호환 키보드/USB 키보드(종류 3) 선택

5. 재부팅


출처: http://kideagle.tistory.com/84 [마운틴스토리]