# 요구사항
- Python 3.10+
- CUDA (GPU 가속 사용 시) 12.6.3 + cudnn 9.18.1.3

# 설치 및 실행

## 설치 (라이브러리)
```
pip install -r requirements.txt
```
## 실행
1. app.py 실행
```
python app.py
```

2. `http://localhost:5000/monitor`를 통해 모니터링 화면 접속
<img width="959" height="539" alt="KakaoTalk_20260204_150754097" src="https://github.com/user-attachments/assets/8d3ae698-3f69-413a-9700-4ec44cb816ee" />

# 실행 전 주의 사항
[코드]
1. `config.py` 파일에서 80번째 줄의 user 파라미터를 사용할 PC의 사용자 이름으로 변경 필요 <br>
`LIDAR_FOLDER = _set_lidar_folder(user="MSI")`

2. **Lidar CSV 사용** (json + /info) → 중간 확인용
    - Tank Challenge / lidarPoints 폴더 내에 `csv_debug` 폴더를 생성하여 실행
    - `server.ipynb` 또는 `app.py`에서 `save_csv` 검색
        - 중간 통합본인 csv를 확인하고 싶다면 ⇒ True
        - 배포본은 저장 공간 여유를 위해 ⇒ False

2. **Detect Mode**는 기본값으로 **True**로 설정

3. 전차 시작점 고정
<img width="566" height="440" alt="image" src="https://github.com/user-attachments/assets/10438089-0955-4655-8f69-0246f7f92745" />

---

[시뮬레이터]
1. LiDAR 설정 값
<img width="482" height="236" alt="image" src="https://github.com/user-attachments/assets/5fc5c139-0947-437a-8a02-3f8cf5a2352c" />

2. Server 설정 값
<img width="455" height="194" alt="image" src="https://github.com/user-attachments/assets/b1d9c2aa-2f71-447c-a539-b77953867c7f" />
