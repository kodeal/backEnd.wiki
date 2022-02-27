## 문제
* 우리 프로젝트는 OpenAI Codex를 이용하여 사용자의 질문에 대한 답변을 구하고 있다.
* 해당 API를 이용하기 위해 Django Project 내에서는 다음과 같이 코드를 구성하고 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155884450-c4438f47-4292-49f6-b788-a59c180ab212.png)

* 2월 6일 기준으로 해당 코드를 통해 OpenAI Codex로부터 웹 페이지에서 입력한 질문에 대한 코드 답변을 **Engine Not Found** 에러와 함께 정상적으로 전달 받지 못하는 문제가 발생하였다. 
* [공식 사이트](https://beta.openai.com/overview)를 확인한 결과 기존의 GPT-3 모델의 대부분이 `code-xxx-001`에서 `text-xxx-001`로 이름이 바뀐 것을 알 수 있었다.
* 엔진 이름이 바뀌면서 설정 값에 대한 차이가 발생하여 문제가 일어난 것으로 보인다.

## 해결
* 
