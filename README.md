# 생물 분류 OOP 계층 시각화

**2026-1 자료구조 과제 2** — OOP 설계 기반 인터랙티브 웹앱 구현 및 풀사이클 배포

## 🔗 링크

| | URL |
|---|---|
| 배포 URL | [https://your-project.vercel.app](https://oop-animal-visualizer-lc.vercel.app/) |
| GitHub | [https://github.com/your-id/your-repo](https://github.com/lclee0520/oop-animal-visualizer-lc) |

## 📌 개요

과제 1에서 설계한 `OrganismADT` 기반 생물 분류 계층 구조를 웹 화면에 시각화하고,
클래스 노드를 클릭했을 때 오버라이딩된 메서드가 실제로 다른 결과를 출력하는
**다형성(Polymorphism)** 인터랙션을 구현한 웹앱입니다.

## 🧬 상속 구조

```
OrganismADT (abstract)
└── Kingdom
    └── Animalia
        └── Chordata
            ├── Mammalia
            │   ├── Carnivora
            │   │   ├── Canidae → Canis → Wolf
            │   │   ├── Felidae → Felis → Cat
            │   │   │          → Panthera → Tiger
            │   │   └── Ursidae → Ursus → PolarBear
            │   ├── Artiodactyla → Cetacea → Delphinidae → Tursiops → Dolphin
            │   └── Primates → Hominidae → Homo → Human
            └── Aves
                └── Accipitriformes → Accipitridae → Aquila → GoldenEagle
```

## ⚙️ 다형성 구현

각 클래스에서 `survive()`와 `show_encyclopedia_info()`를 오버라이딩합니다.
같은 메서드를 호출해도 클래스에 따라 다른 결과가 출력됩니다.

| 인스턴스 | survive() 결과 | 특이사항 |
|---|---|---|
| Wolf | ...및 무리 사냥으로 생존율 증가 | 하울링으로 무리 간 통신 |
| Cat | ...및 단독 매복 사냥 | 야간 시력, 낙하에 강함 |
| Tiger | ...및 단독 기습 사냥 | 수영 가능, 최대 300kg |
| PolarBear | ...및 강력한 후각을 이용한 먹이 탐색 | 검은 피부, 투명한 털 |
| Dolphin | ...및 무리 협동으로 어군 몰이 사냥 | 자기 인식 능력 보유 |
| Human | ...및 사회적 협력과 기술 문명으로 생존 | 언어·문자·기술로 지식 축적 |
| GoldenEagle | ...및 고공 활공으로 광역 사냥 | 시속 300km 급강하, 시력 8배 |

## 🛠️ 기술 스택

- **HTML5** — 단일 파일 구성
- **D3.js v7** — 계층 트리 시각화 및 줌/패닝
- **Tailwind CSS** — 스타일링 (CDN)

## 🚀 실행 방법

별도 설치 없이 `index.html`을 브라우저로 열면 바로 실행됩니다.

```bash
# 또는 로컬 서버로 실행
npx serve .
```
