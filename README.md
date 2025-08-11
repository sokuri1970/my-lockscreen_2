# My Lock Screen 📱

모바일 친화적인 락스크린 웹 애플리케이션입니다. 실시간 시계와 오늘의 할 일 목록을 보여주는 현대적인 UI를 제공합니다.

A mobile-friendly lockscreen web application featuring real-time clock and today's todo list with a modern UI.

## ✨ Features

- **실시간 시계** - 현재 시간과 날짜를 실시간으로 표시
- **할 일 목록** - 오늘의 할 일을 깔끔하게 정리
- **반응형 디자인** - 모바일과 데스크탑 모두 지원
- **글래스모피즘 UI** - 현대적인 반투명 디자인
- **접근성 고려** - ARIA 라벨과 시맨틱 HTML 사용

## 🎨 Design

- **색상 테마**: 다크 모드 기반 (Slate 색상 팔레트)
- **강조색**: Cyan (#22d3ee)과 Violet (#a78bfa)
- **글래스 효과**: 반투명 배경과 블러 효과
- **타이포그래피**: Noto Sans KR 폰트 사용

## 📱 Mobile Optimization

- 375px 최대 너비로 모바일 화면 최적화
- 터치 친화적인 인터페이스
- 세이프 에어리어 지원
- 가로/세로 모드 모두 지원

## 🚀 Getting Started

### Prerequisites
- 웹 브라우저 (Chrome, Safari, Firefox 등)
- 로컬 웹 서버 (선택사항)

### Installation

1. 프로젝트 클론:
```bash
git clone https://github.com/[username]/my-lockscreen_2.git
cd my-lockscreen_2
```

2. 브라우저에서 `index.html` 파일 열기

또는 로컬 서버 실행:
```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

## 📁 Project Structure

```
my-lockscreen_2/
├── index.html          # 메인 HTML 파일
├── style.css           # 스타일시트
└── README.md           # 프로젝트 문서
```

## 🛠️ Customization

### 할 일 목록 수정
`index.html` 파일의 `<ul class="todo-list">` 섹션에서 할 일을 추가/수정할 수 있습니다.

### 색상 테마 변경
`style.css` 파일의 `:root` 섹션에서 CSS 변수를 수정하여 색상을 변경할 수 있습니다.

```css
:root {
  --bg-1: #0f172a;      /* 배경색 1 */
  --bg-2: #1e293b;      /* 배경색 2 */
  --acc-1: #22d3ee;     /* 강조색 1 */
  --acc-2: #a78bfa;     /* 강조색 2 */
}
```

## 📱 Browser Support

- Chrome 88+
- Safari 14+
- Firefox 85+
- Edge 88+

## 🤝 Contributing

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Noto Sans KR](https://fonts.google.com/specimen/Noto+Sans+KR) - Google Fonts
- Glassmorphism design inspiration
- Modern CSS techniques

---

**Made with ❤️ for better mobile experience**
