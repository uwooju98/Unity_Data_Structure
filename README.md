# Unity Data Structure

C#으로 자료구조 및 탐색 알고리즘을 구현하고 Unity에서 동작을 확인하기 위한 학습 프로젝트입니다. 기본 자료구조의 내부 동작과 게임 개발에서의 활용을 이해하는 것을 목표로 합니다.

## 개발 환경

- Unity 6000.3.26f1 / C#
- Generic, ICollection, IDictionary, IComparer 등 컬렉션 관련 개념
- TextMesh Pro 기반 시각화

## 구현 목록

| 분류 | 학습 및 구현 내용 | 코드 |
| --- | --- | --- |
| 연결 리스트 | 단일, 이중, 원형 이중 연결 리스트 | [LinkedList](./Assets/LinkedList/Scripts/) |
| 트리 | 이진 탐색 트리, AVL 트리, 노드 시각화 | [Tree](./Assets/Tree/Scripts/) |
| 우선순위 큐 | 힙 기반 큐, 비교자, 힙 정렬 실습 | [PriorityQueue](./Assets/PriorityQueue/Scripts/) |
| 그래프 | DFS, BFS, 재귀 DFS, BFS 경로 복원, Dijkstra 실습 | [Graph](./Assets/Graph/Scripts/) |
| 해시 테이블 | 기본 해시, 체이닝, 개방 주소법 | [HashTable](./Assets/HashTable/Scripts/) |
| 타일 기반 게임 | 좌표, 맵, 타일 및 플레이어 이동 실습 | [Tile 2D Game](./Assets/Tile%202D%20Game/) |

## 핵심 학습 포인트

### 해시 테이블
- 해시 충돌 처리와 리사이징
- 선형 탐사, 이차 탐사, 이중 해시
- 삭제된 슬롯(tombstone)의 탐색 및 재사용
- 버킷 상태 표시 및 테스트 코드 작성

### 그래프 탐색
- Stack / Queue와 방문 집합 활용
- 이전 노드(previous)를 저장하여 BFS 경로 복원
- 우선순위 큐를 활용한 가중치 경로 탐색 실습

### 트리 및 힙
- 이진 탐색 트리와 AVL 회전 및 균형 유지
- 힙의 삽입 및 제거 과정
- 자료구조 상태와 노드 위치 시각화

## 실행 방법

Unity Hub에서 저장소 루트를 프로젝트로 추가하고 각 기능의 `Scenes/` 폴더에서 실습 씬을 엽니다.

| 실습 | 씬 |
| --- | --- |
| 해시 테이블 | [HashTalbe.unity](./Assets/HashTable/Scenes/HashTalbe.unity) |
| 그래프 | [Graph.unity](./Assets/Graph/Scenes/Graph.unity) |
| 연결 리스트 | [LinkedList.unity](./Assets/LinkedList/Scenes/LinkedList.unity) |
| 우선순위 큐 | [PriorityQueue.unity](./Assets/PriorityQueue/Scenes/PriorityQueue.unity) |
| 트리 | [Tree.unity](./Assets/Tree/Scenes/Tree.unity) |

## 검증 및 외부 리소스

저장소에 테스트용 스크립트가 포함되어 있습니다. 모든 자료구조의 정확성 또는 성능을 검증한 완성 라이브러리는 아닙니다.

현재 브랜치에서 PFStardust 폰트를 제거하고 해시 테이블 UI의 참조를 Pretendard로 교체했습니다. Pretendard 및 타일 스프라이트 등의 출처와 라이선스 고지는 별도로 정리할 예정입니다. 과거 Git 이력의 외부 리소스는 별도 검토 대상입니다.
