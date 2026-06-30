# ShortCut Studio — Vercel 배포 가이드

## 📁 최종 폴더 구조 (이대로 유지!)

```
shortcut-studio/         ← 루트
├── index.html           ← 메인 앱 (public/ 폴더 안에 넣으면 404!)
├── vercel.json          ← 빌드·라우팅 설정
├── api/
│   └── generate.js      ← Serverless Function
└── README.md
```

---

## 🚀 Vercel 배포 (5분 완성)

### 1단계 — GitHub push
```bash
git init
git add .
git commit -m "init"
git remote add origin https://github.com/YOUR_ID/shortcut-studio.git
git push -u origin main
```

### 2단계 — Vercel 연결
1. [vercel.com](https://vercel.com) → **Add New Project**
2. GitHub 저장소 선택
3. 아래 설정 **모두 비워두기** (자동 감지)
   - Framework Preset: **Other**
   - Root Directory: *(비움)*
   - Build Command: *(비움)*
   - Output Directory: *(비움)*
4. **Deploy** 클릭

### 3단계 — 환경변수 추가 (필수!)
Vercel 대시보드 → **Settings → Environment Variables**

| Name | Value |
|------|-------|
| `ANTHROPIC_API_KEY` | `sk-ant-api03-...` |

추가 후 **Deployments → Redeploy** 클릭

---

## ❓ 왜 404가 났었나?

| 원인 | 설명 |
|------|------|
| `public/index.html` 구조 | Vercel의 Output Directory 설정과 충돌 |
| `rewrites` 방식 | `builds` 없이 쓰면 정적 파일을 못 찾음 |
| API 직접 호출 | 브라우저→Anthropic 직접 요청은 CORS로 차단 |

→ **수정:** `index.html`을 루트에 두고, `vercel.json`에 `builds` + `routes` 명시
