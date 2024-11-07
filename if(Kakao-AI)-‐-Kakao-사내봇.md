Java의 비동기
Runnable < Return void과 Callable > Return Future

Kakaobot의 RAG

Document는 직접 생성 및 Pool 분리 (Table 명, Description, Column 및 설명)
 : Pool을 분리하지 않을 경우 정확한 데이터를 이용해도 Hit rate가 낮아짐 (ex. tbl_emoticon_sales 가져와줘 > tbl_emoticon의 점수가 더 높음...!)
Retriever 를 통해 어떤 Document를 이용할 지 선택 (Lexical Sementic Search를 모두 이용)

LLM
 > 범용성 보다는 특화된 단어를 이해할 필요가 있음
 > Fine tuning 진행
 > 각 Task별로 training set과 prompt를 이용해서 SFT(fine tuning 인듯...?)
 : ex. 일상 prompt, SQL 생성 prompt, 설명 prompt
 > LoRa 방식 이용

Multi-turn: 대화 이어가기
 문제: 너무 많은 Memory 사용 및 새로운 주제의 경우 잘못된 정보를 주는 상황이 발생할 수 있음
 > 이어지는 대화인지 새로운 대화인지 판단
 > 이어지는 대화인 경우 새로운 검색이 필요한 지 판단하여 불필요하게 메모리를 잡지 않도록함

![image](https://github.com/user-attachments/assets/a799236b-3eba-494e-98d5-2cc0588cf3ca)
![image](https://github.com/user-attachments/assets/bc9bda77-03ef-4729-9d68-1a0a65a8bea8)

