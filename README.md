# C 자료구조 구현과 자동 검증

수업 과제 50개를 C11로 구현하고, 입력과 기대 출력을 비교하는 Python 검사 도구를 작성했습니다. **GCC·Zig·MSVC에서 각각 178개 검사를 통과했습니다.**

[컴파일러별 검증 결과](results/README.md) · [검사 도구](tools/verify.py) · [실행 방법](#실행-방법)

## 스택 · 넣은 순서의 역순으로 꺼내기

크기가 3인 배열과 마지막 원소의 위치를 나타내는 `top`으로 push/pop을 구현했습니다. 가득 차면 더 넣지 않고, 비어 있으면 꺼내지 않도록 먼저 상태를 확인합니다.

<table>
<tr><th>입력 → 출력</th><th>확인한 동작</th></tr>
<tr><td><pre>+ 3 → pushed
+ 5 → pushed
+ 9 → pushed
+ 1 → full
  - → popped=9
  - → popped=5
  - → popped=3
  - → empty</pre></td><td>
<p><b>3·5·9를 넣으면 9·5·3 순서로 나옵니다.</b><br>네 번째 삽입은 <code>full</code>, 빈 스택의 삭제는 <code>empty</code>로 처리합니다.</p>
<p>MSVC 실행 기록에서 입력과 출력을 짝지어 표시했습니다. 마지막 <code>q</code>를 입력하면 종료합니다.</p>
<p><a href="week12/assignment02_03_stack.c">스택 코드</a> · <a href="week12/results/sample_run_msvc.txt">실제 실행 로그</a><br><a href="tests/function_contracts.c">경계·재사용 함수 검사</a> · <a href="week12/README.md">풀이와 실행법</a></p>
</td></tr>
</table>

## 정수 거듭제곱 · 계산 전 범위 확인

입력 범위 안에서도 100의 5제곱은 32비트 부호 있는 정수에 담을 수 없습니다. `long long`으로 한 단계씩 곱하면서 `int`의 범위를 벗어나는지 검사하고, 통과할 때만 거듭제곱 함수를 호출합니다.

| 입력 (밑, 지수) | 기대 동작 | 검사 목적 |
| --- | --- | --- |
| `-2 30` | 1,073,741,824 반환 | 짝수 지수와 큰 양수 |
| `0 0` | 1 반환 | 지수 0에 대한 과제 규칙 |
| `3 -1` | 종료 코드 1 | 지수 범위 위반 |
| `100 5` | 오버플로 메시지와 종료 코드 1 | 결과 범위 초과 |

[거듭제곱 코드](week10/assignment03_power.c) · [경계값 검사](tools/verify.py#L101-L104) · [MSVC 검사 결과](results/verification_msvc.json) · [배열 복사와 함수 실습](week10/README.md)

## 검증 범위

Python 도구로 각 C 프로그램을 독립 빌드하고 기대 출력·종료 코드와 비교했습니다. 학점 경계, 0 분모, 정수 오버플로와 반복 종료를 검사하고, 배열·스택 함수는 C의 `assert`로 상태와 값을 확인했습니다.

| 실행 환경 | 결과 | 근거 |
| --- | --- | --- |
| Linux x86_64 · GCC 11.4.0 | 50개 프로그램 · 178개 검사 통과 | [GCC 기록](results/verification_gcc_linux.json) |
| Windows · Zig 0.14.1 | 50개 프로그램 · 178개 검사 통과 | [Zig 기록](results/verification.json) |
| Windows x64 · MSVC 19.44.35230 | 50개 프로그램 · 178개 검사 통과 | [MSVC 기록](results/verification_msvc.json) |

세 환경 모두 C11 표준을 적용하고 컴파일 경고를 오류로 처리했습니다. [검증 도구](tools/verify.py) · [기대 출력](tests/programs.json) · [세부 검증 범위](results/README.md)

## 주차별 코드

| 실습 | 다룬 내용 | 실행 프로그램 |
| --- | --- | ---: |
| [week01](week01/README.md) | 개발 환경과 첫 실행 | 4 |
| [week02](week02/README.md) | 변수·문자·실수 | 4 |
| [week03](week03/README.md) | 상수와 자료형 | 5 |
| [week04](week04/README.md) | 전처리·헤더·입출력 | 5 |
| [week05](week05/README.md) | 산술식과 비교 | 4 |
| [week06](week06/README.md) | 논리 연산과 수치 계산 | 4 |
| [week07](week07/README.md) | 조건문과 문자 판별 | 4 |
| [week08](week08/README.md) | 반복문 | 4 |
| [week09](week09/README.md) | 배열과 행렬 연산 | 4 |
| [week10](week10/README.md) | 함수와 원형 | 4 |
| [week11](week11/README.md) | 배열 함수·난수·재귀 | 3 |
| [week12](week12/README.md) | 변수 유효범위와 스택 | 2 |
| [week13](week13/README.md) | 포인터와 배열 | 3 |

실습자료 순서로 구성했으며, 각 문서에서 **요구사항 → 풀이 → 실행 결과**와 개별 실행 명령을 확인할 수 있습니다.

## 실행 방법

전체 검사는 Python 3.10 이상과 C11 컴파일러로 실행합니다.

```bash
git clone https://github.com/ktw25079/Programming_Language.git
cd Programming_Language
python3 tools/verify.py --cc gcc
```

개별 프로그램은 Python 없이 실행할 수 있습니다. [컴파일러별 실행 안내](docs/reproduction.md) · [Visual Studio 솔루션](week01/mybook/README.md)

| 경로 | 내용 |
| --- | --- |
| [docs/](docs/README.md) | 교재 문제 번호, 풀이 조건과 빌드 방법 |
| [tests/](tests/README.md) | 프로그램 목록과 기대 출력 |
| [tools/](tools/README.md) | 컴파일·실행·경계값 검사 도구 |
| [results/](results/README.md) | 실제 검증 결과와 소스 해시 |
