# llm-practical-guide

ChatGPT를 잘 쓰는 것과 LLM으로 서비스를 만드는 것은 다릅니다. 이 저장소는 LLM이 어떻게 만들어졌는지 이해하고, 내 PC에서 오픈소스 LLM을 돌려 보고, 프롬프트 엔지니어링과 LangChain으로 LLM 앱을 만드는 과정을 실습합니다.

유튜브 강의: [LLM 실전 활용: 원리를 알고 제대로 쓰는 법](https://www.youtube.com/playlist?list=PLTb2xXbCQTOk)

## 구성

| 파일 | 내용 |
|---|---|
| [01_LLM과_프롬프트_엔지니어링_LangChain.ipynb](01_LLM과_프롬프트_엔지니어링_LangChain.ipynb) | LLM의 발전(스케일링 법칙, RLHF), 최신 LLM 동향(MoE, 오픈소스 모델), 로컬 LLM 실행, 프롬프트 엔지니어링, LangChain 프롬프트 템플릿과 체인, 대화 메모리 |

## 실행 환경

- Python 3.10에서 테스트했습니다.
- 라이브러리 버전에 따라 결과가 달라질 수 있으니 `requirements.txt`로 설치하는 것을 권장합니다.

```bash
python -m venv .venv            # 또는 conda create -n llm-practical-guide python=3.10
pip install -r requirements.txt
```

- `requirements.txt`의 PyTorch는 CUDA 12.1 버전입니다. GPU가 없거나 다른 CUDA 버전을 쓰면 https://pytorch.org 에서 환경에 맞는 설치 명령을 확인하세요.

## API 키 설정

`.env.example`을 복사해 `.env` 파일을 만들고 값을 채우세요. `.env`는 깃허브에 올라가지 않도록 `.gitignore`에 들어 있습니다.

```bash
cp .env.example .env
```


## 참고

- 로컬 LLM 실습은 Google의 경량 모델 `gemma-3-270m-it`(약 2.7억 파라미터)을 사용합니다. GPU 없이 CPU로도 실행됩니다.
- Gemma는 사용 라이선스 동의가 필요합니다. 허깅페이스에 로그인한 뒤 https://huggingface.co/google/gemma-3-270m-it 에서 라이선스에 동의하고, 발급받은 Access Token을 `.env`의 `HF_TOKEN`에 넣으세요.

## 문의

강의 문의: rlaalstn1504@naver.com
