# GuessingGame의 numberguessing.py의 wiki
# 소스 코드
1부터 사용자가 설정한 숫자 사이의 랜덤 숫자를 맞추는 게임
## 주요 정의된 변수
### attempts_list 
시도 횟수 저장 리스트
### Answers_for_each_stage_list
각 스테이지별 답 저장 리스트
## 함수
### show_score
사용자가 현재까지 맞춘 시도 횟수 중 가장 적은 시도 횟수 print
### end_score
게임이 끝나고 나서 전체적인 결과를 보여주는 함수
### start_game
사용자에게 랜덤 숫자 범위를 받아 게임을 시작
맞추면 show_score 실행 이후 Answers_for_each_stage_list에 현재 문제의 정답 저장
입력한 값이 랜덤 값보다 높으면 낮다고 알림
입력한 값이 랜덤 값보다 낮으면 높다고 알림
### __name__ == '__main__'
메인 시작 함수
# 사용한 브렌치
## main
병합 목적의 브렌치
## hotfix
수정 목적의 브렌치
### insights -> network 병합 기록 확인가능
#### check hotfix branch 부터 Upgrade end score 까진 ff merge
#### simple fix 부분은 --no-ff merge로 진행해보았음

# 문서링크
[원 저작자의 Repository](https://github.com/danielfatalin/Easygames)
