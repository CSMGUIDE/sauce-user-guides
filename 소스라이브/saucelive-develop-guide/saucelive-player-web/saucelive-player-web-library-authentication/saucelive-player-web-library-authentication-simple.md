---
title: 간편 인증
excerpt: '회원 ID 와 닉네임을 플레이어에 직접 전달하는 인증 방식입니다. 서버 구현 없이 적용할 수 있고, 보안 강화가 필요해지면 JWT 인증으로 전환합니다.'
icon: 🪪
deprecated: false
hidden: false
metadata:
  robots: index
---

<HTMLBlock>{`
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>간편 인증 — 소스라이브 플레이어</title>
<style>
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.css');


html { scroll-behavior: smooth; }
body {
  --brand: #FF5F00;
  --brand-light: rgba(255,95,0,0.06);
  --brand-border: rgba(255,95,0,0.2);
  --dev: #6366f1;
  --dev-light: rgba(99,102,241,0.07);
  --green: #10b981;
  --green-light: rgba(16,185,129,0.07);
  --amber: #f59e0b;
  --amber-light: rgba(245,158,11,0.07);
  --red: #ef4444;
  --red-light: rgba(239,68,68,0.06);
  --surface: #fff;
  --bg: #f8fafc;
  --border: #e8edf3;
  --text-dark: #1a2332;
  --text-mid: #52627a;
  --text-light: #9aaab8;
  --code-bg: #1e2637;
  --code-text: #e2e8f0;
}

* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: 'Pretendard', -apple-system, sans-serif;
  color: var(--text-dark);
  line-height: 1.6;
}
.sl-wrap {
  max-width: 860px;
  margin: 0 auto;
  padding: 0 32px 80px;
}
.sl-wrap a, .sl-wrap a:link, .sl-wrap a:visited, .sl-wrap a:hover, .sl-wrap a:active, .sl-wrap a:focus{
  text-decoration: none !important;
  color: inherit !important;
}
.sl-wrap code{
  font-family: 'SF Mono', 'Fira Code', monospace;
  font-size: .88em;
  background: var(--bg);
  padding: 2px 6px;
  border-radius: 4px;
  border: 1px solid var(--border);
  color: var(--brand);
}

/* ── 페이지 메타 바 ──
   타이틀과 리드 문단은 ReadMe 네이티브(frontmatter title / excerpt)가 담당한다.
   여기엔 '시작하기 전에 판단할 정보'(소요 시간·사전 조건)만 둔다. */
.page-meta {
  display: flex; gap: 8px; flex-wrap: wrap;
  padding-bottom: 22px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 30px;
}

/* ── 인트로 메타 ── */
.meta-chip span { font-size: 14px; }
.meta-chip {
  display: inline-flex; align-items: center; gap: 6px;
  font-size: .82rem; font-weight: 600; color: var(--text-mid);
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 4px 12px;
}

/* ── 섹션 ── */
.section { margin-bottom: 44px; }
.section-title {
  font-size: 1.1rem; font-weight: 800;
  color: var(--text-dark);
  margin-bottom: 6px;
  display: flex; align-items: center; gap: 8px;
}
.section-title::before {
  content: '';
  display: inline-block;
  width: 3px; height: 18px;
  background: var(--brand);
  border-radius: 2px;
  flex-shrink: 0;
}
.section-sub {
  font-size: .92rem; color: var(--text-mid);
  margin-bottom: 16px; line-height: 1.7;
  padding-left: 11px;
}

/* ── 인증 방식 선택 카드 ── */
.auth-cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  margin-bottom: 8px;
}
.auth-card {
  padding: 18px 16px;
  border-radius: 12px;
  border: 1.5px solid var(--border);
  background: var(--surface);
}
.auth-card.recommended {
  border-color: var(--brand);
  background: var(--brand-light);
}
.auth-card-top {
  display: flex; align-items: center; justify-content: space-between;
  margin-bottom: 8px;
}
.auth-emoji { font-size: 20px; }
.auth-rec-tag {
  font-size: 10px; font-weight: 800;
  color: var(--brand); background: rgba(255,95,0,.12);
  padding: 2px 8px; border-radius: 20px;
  letter-spacing: .4px; text-transform: uppercase;
}
.auth-card h3 { font-size: .95rem; font-weight: 800; margin-bottom: 5px; }
.auth-card p { font-size: .83rem; color: var(--text-mid); line-height: 1.6; margin-bottom: 10px; }
.auth-pill-wrap { display: flex; flex-wrap: wrap; gap: 5px; }
.auth-pill {
  font-size: .75rem; font-weight: 600;
  padding: 2px 9px; border-radius: 20px;
  border: 1px solid var(--border);
  color: var(--text-mid);
}
.auth-pill.good { background: var(--green-light); color: var(--green); border-color: rgba(16,185,129,.2); }
.auth-pill.warn { background: var(--amber-light); color: var(--amber); border-color: rgba(245,158,11,.2); }

/* ── 비교 테이블 ── */
.compare-table {
  width: 100%;
  min-width: 480px;
  border-collapse: collapse;
  font-size: .88rem;
  margin: 0;
  border-radius: 10px;
  overflow: hidden;
  border: 1.5px solid var(--border);
}
.compare-table th {
  padding: 11px 14px;
  background: var(--bg);
  font-weight: 700;
  color: var(--text-mid);
  text-align: left;
  border-bottom: 1.5px solid var(--border);
  font-size: .82rem;
  white-space: nowrap;
}
.compare-table th.brand { color: var(--brand); }
.compare-table td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid);
  vertical-align: middle;
  line-height: 1.6;
}
.compare-table tr:last-child td { border-bottom: none; }
/* 인증 방식 비교 — 카드 내용을 헤더로 통합 (merged) */
.compare-table { min-width: 680px; }
.compare-table thead th { vertical-align: top; }
.compare-table thead th:not(:first-child) { white-space: normal; min-width: 150px; }
.ct-head { display: flex; align-items: center; gap: 5px; flex-wrap: wrap; margin-bottom: 6px; }
.ct-emoji { font-size: 16px; }
.ct-name { font-size: .9rem; font-weight: 800; color: var(--text-dark); }
.compare-table th.brand .ct-name { color: var(--brand); }
.ct-rec { font-size: 9px; font-weight: 800; color: var(--brand); background: rgba(255,95,0,.12); padding: 2px 7px; border-radius: 20px; letter-spacing: .3px; }
.ct-desc { display: block; font-size: .76rem; font-weight: 400; color: var(--text-mid); line-height: 1.5; white-space: normal; }
.compare-table td:first-child {
  font-weight: 600; color: var(--text-dark);
  background: var(--bg); white-space: nowrap;
}
.dot-yes { color: var(--green); font-weight: 700; }
.dot-no  { color: var(--text-light); }

/* ── 탭 (CSS-only) ── */
input[type="radio"] { display: none; }
.tab-wrap { margin-bottom: 8px; }
.tabs {
  display: flex; gap: 4px;
  border-bottom: 2px solid var(--border);
  margin-bottom: 24px;
}
.tab-label {
  padding: 9px 20px;
  font-size: .9rem; font-weight: 700;
  color: var(--text-light);
  cursor: pointer;
  border-bottom: 2.5px solid transparent;
  margin-bottom: -2px;
  transition: color .15s, border-color .15s;
  display: flex; align-items: center; gap: 6px;
  white-space: nowrap;
}
.tab-label:hover { color: var(--brand); }
/* 라이브 환경 fallback (CSS-only :checked 깨질 때 onclick IIFE가 .is-active 토글) */
.sl-wrap.sl-wrap .tab-label.is-active {
  color: var(--brand) !important;
  border-bottom-color: var(--brand) !important;
}
#tab-guest:checked ~ .tabs label[for="tab-guest"], #tab-simple:checked ~ .tabs label[for="tab-simple"], #tab-jwt:checked ~ .tabs label[for="tab-jwt"], #tab-inplayer:checked ~ .tabs label[for="tab-inplayer"]{
  color: var(--brand);
  border-bottom-color: var(--brand);
}
.panel { display: none; }
#tab-guest:checked    ~ .panels #p-guest, #tab-simple:checked   ~ .panels #p-simple, #tab-jwt:checked      ~ .panels #p-jwt, #tab-inplayer:checked ~ .panels #p-inplayer{ display: block; }

/* ── 적합 상황 callout ── */
.fit-callout {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  font-size: .88rem; color: var(--text-mid);
  margin-bottom: 20px; line-height: 1.65;
}
.fit-callout.guest-fit  { background: var(--bg); border: 1.5px solid var(--border); }
.fit-callout.simple-fit { background: var(--amber-light); border: 1.5px solid rgba(245,158,11,.25); }
.fit-callout.jwt-fit      { background: var(--green-light); border: 1.5px solid rgba(16,185,129,.25); }
.fit-callout.inplayer-fit { background: var(--dev-light); border: 1.5px solid rgba(99,102,241,.25); }
.fit-callout strong { color: var(--text-dark); }
.fit-callout.simple-fit strong { color: #b45309; }
.fit-callout.jwt-fit    strong { color: #0d9e72; }
.fit-callout.inplayer-fit strong { color: var(--dev); }

/* ── 업그레이드 트리거 ── */
.upgrade-triggers {
  display: flex; flex-direction: column; gap: 8px;
  margin-bottom: 0;
}
.upgrade-trigger {
  display: flex; align-items: flex-start; gap: 12px;
  padding: 13px 15px;
  background: var(--surface);
  border: 1.5px solid var(--border);
  border-radius: 10px;
}
.upgrade-trigger:hover { border-color: var(--dev); }
.ut-icon { font-size: 16px; flex-shrink: 0; margin-top: 2px; }
.ut-text { font-size: .87rem; color: var(--text-mid); line-height: 1.6; }
.ut-text strong { color: var(--text-dark); font-weight: 700; }

/* ── 파라미터 테이블 ── */
.param-table {
  width: 100%;
  border-collapse: collapse;
  font-size: .87rem;
  margin: 16px 0;
  border-radius: 10px;
  overflow: hidden;
  border: 1.5px solid var(--border);
}
.param-table th:nth-child(4), .param-table td:nth-child(4) { min-width: 120px; }
.param-table th:nth-child(5), .param-table td:nth-child(5) { min-width: 280px; }
.param-table { display: block; overflow-x: auto; -webkit-overflow-scrolling: touch; }
.param-table th {
  padding: 10px 14px;
  background: var(--bg);
  font-weight: 700;
  color: var(--text-mid);
  text-align: left;
  border-bottom: 1.5px solid var(--border);
  font-size: .81rem;
  text-transform: uppercase; letter-spacing: .3px;
}
.param-table td {
  padding: 10px 14px;
  border-bottom: 1px solid var(--border);
  color: var(--text-mid);
  vertical-align: top; line-height: 1.6;
}
.param-table tr:last-child td { border-bottom: none; }
.param-table td:first-child {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .82rem; color: var(--brand);
  font-weight: 600; white-space: nowrap;
}
.param-table td:nth-child(2) {
  font-family: 'SF Mono','Fira Code',monospace;
  font-size: .81rem; color: var(--dev);
}
.req { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: rgba(255,95,0,.1); color: var(--brand); white-space: nowrap; }
.opt-badge { display: inline-block; font-size: 10px; font-weight: 700;
  padding: 1px 7px; border-radius: 20px;
  background: var(--bg); color: var(--text-light);
  border: 1px solid var(--border); white-space: nowrap; }

/* ── 코드 블록 ── */
.code-block {
  position: relative;
  background: var(--code-bg);
  border-radius: 10px;
  overflow: hidden;
  margin-bottom: 16px;
}
.code-header {
  display: flex; align-items: center; justify-content: space-between;
  padding: 10px 16px;
  background: rgba(255,255,255,.04);
  border-bottom: 1px solid rgba(255,255,255,.07);
}
.code-lang {
  font-size: 11px; font-weight: 700; letter-spacing: .6px;
  text-transform: uppercase; color: var(--text-light);
}
.copy-btn {
  font-size: 11px; font-weight: 600;
  color: var(--text-light);
  background: rgba(255,255,255,.06);
  border: 1px solid rgba(255,255,255,.1);
  border-radius: 6px; padding: 3px 10px;
  cursor: pointer; transition: background .15s, color .15s;
  font-family: inherit;
}
.copy-btn:hover { background: rgba(255,255,255,.12); color: #fff; }
.copy-btn.copied { color: var(--green); border-color: var(--green); }
.sl-wrap pre{
  padding: 18px 20px; overflow-x: auto;
  font-family: 'SF Mono','Fira Code','Cascadia Code',monospace;
  font-size: .84rem; line-height: 1.75; color: var(--code-text);
}
.c  { color: #64748b; font-style: italic; }
.s  { color: #86efac; }
.k  { color: #93c5fd; }
.v  { color: #fca5a5; }
.t  { color: #f0abfc; }
.p  { color: #94a3b8; }
.fn { color: #fde68a; }

/* ── note ── */
.note {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--amber-light);
  border: 1px solid rgba(245,158,11,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note strong { color: var(--text-dark); }
.note-info {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--dev-light);
  border: 1px solid rgba(99,102,241,.18);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-info strong { color: var(--dev); }
.note-green {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px; border-radius: 8px;
  background: var(--green-light);
  border: 1px solid rgba(16,185,129,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-green strong { color: var(--green); }

/* ── nav-next ── */
.nav-next {
  display: flex; align-items: center; justify-content: space-between; gap: 16px;
  padding: 16px 20px; border-radius: 10px;
  border: 1.5px solid var(--border);
  background: var(--surface); margin-top: 48px;
  transition: border-color .18s, box-shadow .18s;
}
.nav-next:hover { border-color: var(--brand); box-shadow: 0 4px 18px rgba(255,95,0,.08); }
.nav-next-label { font-size: .82rem; color: var(--text-light); margin-bottom: 3px; }
.nav-next-title { font-size: 1rem; font-weight: 800; color: var(--text-dark); }
.nav-next-arrow { font-size: 20px; color: var(--brand); flex-shrink: 0; }

.divider { height: 1px; background: var(--border); margin: 36px 0; }
.subsection-title {
  font-size: .95rem; font-weight: 700; color: var(--text-dark);
  margin: 24px 0 10px;
}

.table-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin-bottom: 16px;
}

@media (max-width: 640px) {
  .sl-wrap { padding: 0 16px 60px; }
  .auth-cards { grid-template-columns: 1fr; }
  .tabs { flex-wrap: wrap; gap: 2px; }
  .tab-label { padding: 7px 12px; font-size: .82rem; }
}
.note-warn {
  display: flex; gap: 10px; align-items: flex-start;
  padding: 14px 16px;
  border-radius: 8px;
  background: var(--red-light, rgba(239,68,68,0.06));
  border: 1px solid rgba(239,68,68,.2);
  font-size: .88rem; color: var(--text-mid);
  margin-top: 16px; line-height: 1.65;
}
.note-warn strong { color: var(--red, #ef4444); }

/* ── 인증 방식 선택 도우미 ── */
.wizard {
  background: var(--bg);
  border: 1.5px solid var(--border);
  border-radius: 14px;
  padding: 28px 24px;
}
.wiz-progress {
  display: flex; align-items: center; gap: 0;
  margin-bottom: 28px;
}
.wiz-step-dot {
  width: 28px; height: 28px; border-radius: 50%;
  background: var(--border); color: var(--text-light);
  font-size: .8rem; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0; transition: background .2s, color .2s;
}
.wiz-step-dot.active {
  background: var(--brand); color: #fff;
}
.wiz-step-dot.done {
  background: var(--green); color: #fff;
}
.wiz-step-line {
  flex: 1; height: 2px;
  background: var(--border);
}
.wiz-q-text {
  font-size: 1.05rem; font-weight: 800;
  color: var(--text-dark); margin-bottom: 16px;
}
.wiz-options {
  display: grid; grid-template-columns: 1fr 1fr; gap: 10px;
}
.wiz-btn {
  display: flex; flex-direction: column; align-items: flex-start; gap: 4px;
  padding: 16px 18px;
  background: var(--surface);
  border: 1.5px solid var(--border);
  border-radius: 12px;
  cursor: pointer; text-align: left;
  transition: border-color .18s, box-shadow .18s, transform .15s;
  font-family: inherit;
}
.wiz-btn:hover {
  border-color: var(--brand);
  box-shadow: 0 4px 14px rgba(255,95,0,.08);
  transform: translateY(-1px);
}
.wiz-btn-emoji { font-size: 20px; margin-bottom: 2px; }
.wiz-btn-label { font-size: .95rem; font-weight: 800; color: var(--text-dark); }
.wiz-btn-sub   { font-size: .82rem; color: var(--text-mid); line-height: 1.5; }
.wiz-result-inner {
  border-radius: 12px;
  border: 1.5px solid var(--border);
  padding: 22px 22px 18px;
  background: var(--surface);
}
.wiz-result-inner.jwt-result    { border-color: var(--brand); background: var(--brand-light); }
.wiz-result-inner.simple-result { border-color: var(--dev); background: var(--dev-light); }
.wiz-result-inner.guest-result    { border-color: var(--border); background: var(--surface); }
.wiz-result-inner.inplayer-result { border-color: var(--purple, #8b5cf6); background: rgba(139,92,246,0.07); }
.wiz-result-top {
  display: flex; align-items: center; gap: 14px; margin-bottom: 12px;
}
.wiz-result-emoji { font-size: 28px; flex-shrink: 0; }
.wiz-result-label { font-size: .8rem; color: var(--text-mid); font-weight: 600; margin-bottom: 3px; }
.wiz-result-title { font-size: 1.15rem; font-weight: 800; color: var(--text-dark); }
.wiz-rec-badge {
  display: inline-block;
  font-size: .72rem; font-weight: 700;
  color: #fff; background: var(--brand);
  border-radius: 4px; padding: 1px 7px;
  margin-left: 6px; vertical-align: middle;
}
.wiz-result-reason {
  font-size: .9rem; color: var(--text-mid); line-height: 1.7;
  margin-bottom: 16px;
}
.wiz-result-actions { display: flex; gap: 10px; align-items: center; }
.wiz-goto-btn {
  padding: 9px 20px;
  background: var(--brand); color: #fff;
  border: none; border-radius: 8px;
  font-size: .88rem; font-weight: 700;
  cursor: pointer; font-family: inherit;
  transition: opacity .15s;
}
.wiz-goto-btn:hover { opacity: .88; }
.wiz-reset-btn {
  padding: 9px 16px;
  background: transparent; color: var(--text-mid);
  border: 1.5px solid var(--border); border-radius: 8px;
  font-size: .85rem; font-weight: 600;
  cursor: pointer; font-family: inherit;
  transition: border-color .15s, color .15s;
}
.wiz-reset-btn:hover { border-color: var(--text-mid); color: var(--text-dark); }
.wiz-inplayer-note {
  margin-top: 14px;
  font-size: .82rem; color: var(--text-light); line-height: 1.6;
}
@media (max-width: 640px) {
  .wizard { padding: 20px 16px; }
  .wiz-options { grid-template-columns: 1fr; }
}

/* ── ReadMe.io main.css 'pre' override defense (2026-05-26) ── */
.sl-wrap.sl-wrap pre{
  background: transparent !important;
  color: var(--code-text) !important;
}

/* ── ReadMe.io CSS-only radio 탭 노출 방어 (2026-05-26 · R17) ── */
.sl-wrap.sl-wrap input[type="radio"]{
  display: none !important;
  position: absolute !important;
  opacity: 0 !important;
  pointer-events: none !important;
}

/* ===== 다크 모드 (ReadMe data-color-mode) ===== */
[data-color-mode="dark"] .sl-wrap{
  --bg: #0d1117;
  --surface: #161b26;
  --border: #2a3340;
  --text-dark: #e6edf3;
  --text-mid: #9bacc0;
  --text-light: #6b7a8d;
  color: var(--text-dark);
  --brand-light: rgba(255,122,51,.14);
  --brand-border: rgba(255,122,51,.32);
  --dev: #818cf8;
  --dev-light: rgba(129,140,248,.15);
  --green: #34d399;
  --green-light: rgba(52,211,153,.15);
  --amber: #fbbf24;
  --amber-light: rgba(251,191,36,.15);
  --red: #f87171;
  --red-light: rgba(248,113,113,.15);
  --purple: #a78bfa;
  --purple-light: rgba(167,139,250,.15);
  --code-bg: #11151f;
  --code-comment: #7d8da3;
}
[data-color-mode="dark"] .sl-wrap .fit-callout.simple-fit strong{ color:#fbbf24; }
[data-color-mode="dark"] .sl-wrap .fit-callout.jwt-fit strong{ color:#34d399; }
@media (prefers-color-scheme: dark){
  [data-color-mode="system"] .sl-wrap{
  --bg: #0d1117;
  --surface: #161b26;
  --border: #2a3340;
  --text-dark: #e6edf3;
  --text-mid: #9bacc0;
  --text-light: #6b7a8d;
  color: var(--text-dark);
  --brand-light: rgba(255,122,51,.14);
  --brand-border: rgba(255,122,51,.32);
  --dev: #818cf8;
  --dev-light: rgba(129,140,248,.15);
  --green: #34d399;
  --green-light: rgba(52,211,153,.15);
  --amber: #fbbf24;
  --amber-light: rgba(251,191,36,.15);
  --red: #f87171;
  --red-light: rgba(248,113,113,.15);
  --purple: #a78bfa;
  --purple-light: rgba(167,139,250,.15);
  --code-bg: #11151f;
  --code-comment: #7d8da3;
  }
  [data-color-mode="system"] .sl-wrap .fit-callout.simple-fit strong{ color:#fbbf24; }
  [data-color-mode="system"] .sl-wrap .fit-callout.jwt-fit strong{ color:#34d399; }
}

/* ===== 다크 모드 컴포넌트 보정 (세션18) ===== */
[data-color-mode="dark"] .sl-wrap .wiz-step-dot:not(.active):not(.done){ background:#39475a; color:#c4d2e0; }
[data-color-mode="dark"] .sl-wrap .wiz-step-line{ background:#39475a; }
@media (prefers-color-scheme: dark){
  [data-color-mode="system"] .sl-wrap .wiz-step-dot:not(.active):not(.done){ background:#39475a; color:#c4d2e0; }
  [data-color-mode="system"] .sl-wrap .wiz-step-line{ background:#39475a; }
}
/* ── R29 방어: ReadMe .markdown-body table { display:block } 무력화 ──
   main.css 가 모든 <table> 을 display:block 으로 만든다. 그러면 내부에
   anonymous table box 가 생겨 **셀이 내용 크기로 축소**되고, width:100% 는
   block 인 <table> 에만 적용돼 표가 좁게 그려진다.
   내용이 긴 표는 우연히 넓어 보여 눈에 안 띄지만, 셀이 짧은 표에서 바로 드러난다.
   ReadMe 자신도 .rdmd-table table { display:table } 로 되돌린다. */
.sl-wrap.sl-wrap .compare-table{ display: table !important; width: 100% !important; }
/* ── 본문 텍스트 링크 확정 스타일 ── */
.sl-wrap.sl-wrap a.sl-link{
  color: var(--brand) !important;
  font-weight: 600;
  text-decoration: underline !important;
  transition: color .15s ease;
}
.sl-wrap.sl-wrap a.sl-link:hover{
  color: #e65600 !important;
  text-decoration: none !important;
}

/* -- 긴 인라인 code 줄바꿈 (세션 37 렌더 감사) -- */
/* URL 이나 긴 API 이름이 든 인라인 code 가 안 쪼개져 본문이 가로로 밀리던 문제.
   코드 블록 안은 자체 가로 스크롤이 정본이므로 제외한다.
   ⚠ 이 주석에 꺾쇠 태그 토큰을 넣지 말 것 — 린터가 실제 마크업으로 오인한다 (세션 37 실측) */
.sl-wrap.sl-wrap code{ overflow-wrap: anywhere; word-break: break-word; }
.sl-wrap.sl-wrap pre code{ overflow-wrap: normal; word-break: normal; }
</style>
</head>
<body>
<div class="sl-wrap" onclick="(function(e){if(e.button!==0)return;if(e.metaKey)return;if(e.ctrlKey)return;if(e.shiftKey)return;if(e.altKey)return;if(e.defaultPrevented)return;var t=e.target;if(!t)return;if(!t.closest)return;var a=t.closest('a');if(!a)return;var h=a.getAttribute('href');if(!h)return;if(h.indexOf('/docs/')!==0)return;if(h.indexOf('#')!==-1)return;if(a.target){if(a.target!=='_self')return}var ls=document.querySelectorAll('a.rm-Sidebar-link');for(var i=0;i!==ls.length;i++){if(ls[i].getAttribute('href')===h){var p=location.pathname;e.preventDefault();ls[i].click();setTimeout(function(){if(location.pathname===p){location.href=h}},400);return}}})(event)">
<div class="page-meta">
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 10분</div>
    <div class="meta-chip"><span>📋</span> 사전 조건: <a class="sl-link" href="/docs/saucelive-player-web-library-authentication">인증 방식</a> 선택</div>
</div>

<div class="section" id="sl-simple">
  <div class="section-title">간편 인증 적용</div>
        <div class="fit-callout simple-fit">
          ⚡ <span><strong>이 방식이 적합한 상황</strong> — JWT 서버 구현이 어려울 때.</span>
        </div>

        <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;">
          설치 코드의 <code>init</code> 옵션 <code>auth.member</code>로 회원 ID와 닉네임을 직접 전달합니다.
          서버 구현 없이 빠르게 적용할 수 있지만 위변조 방지가 되지 않습니다.
        </p>

        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">HTML — 간편 인증</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre><span class="c">&lt;!-- &lt;head&gt; 안: 설치 코드 --&gt;</span>
<span class="t">&lt;script&gt;</span>(function(w,n){var s=w[n]=w[n]||{};s.Player=s.Player||function(){(s.Player.q=s.Player.q||[]).push(arguments)}})(window,<span class="s">'SauceLive'</span>);<span class="t">&lt;/script&gt;</span>
<span class="t">&lt;script</span> <span class="k">async</span> <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/static/web-sdk/saucelive-player.min.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
    <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
    <span class="k">auth</span>: {
      <span class="k">member</span>: {
        <span class="k">memberId</span>: <span class="s">'고객사 회원 고유 ID'</span>,  <span class="c">// 필수</span>
        <span class="k">nickname</span>: <span class="s">'채팅에 표시될 닉네임'</span>, <span class="c">// 필수</span>
        <span class="k">age</span>: <span class="s">'20'</span>,      <span class="c">// 선택 (통계용: 10, 20, 30, 40, 50, 60)</span>
        <span class="k">gender</span>: <span class="s">'m'</span>,   <span class="c">// 선택 (통계용: 'm' 남성, 'w' 여성)</span>
      },
    }
  });
<span class="t">&lt;/script&gt;</span>

<span class="c">&lt;!-- 플레이어 컨테이너 --&gt;</span>
<span class="t">&lt;div</span> <span class="k">id</span><span class="p">=</span><span class="s">"saucelive-player"</span><span class="t">&gt;&lt;/div&gt;</span></pre>
        </div>

        <div class="table-scroll">
        <table class="param-table">
          <thead>
            <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
          </thead>
          <tbody>
            <tr><td>memberId</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>고객사 고유 회원 ID</td></tr>
            <tr><td>nickname</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>채팅창에 표시되는 닉네임</td></tr>
            <tr><td>age</td><td>String</td><td><span class="opt-badge">선택</span></td><td>—</td><td>통계용 나이대(<code>'10'</code>, <code>'20'</code> …)</td></tr>
            <tr><td>gender</td><td>String</td><td><span class="opt-badge">선택</span></td><td>—</td><td>통계용 성별(<code>'m'</code> 남성, <code>'w'</code> 여성)</td></tr>
          </tbody>
        </table>
        </div>
        <div class="note-info">
          📘 <span><code>memberType</code>은 쓰지 않습니다. 간편 인증 시청자는 모두 회원입니다.</span>
        </div>

        <div class="subsection-title">로그인 상태에 따른 분기 처리 예시</div>
        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">JavaScript</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre><span class="c">// 설치 코드의 init 을 로그인 상태에 따라 나눕니다</span>
<span class="c">// 1. 몰 서버가 페이지에 넣은 로그인 회원 정보. 로그인 하지 않은 상태면 null</span>
const member = window.MALL_MEMBER ?? null;

SauceLive.<span class="fn">Player</span>(<span class="s">'init'</span>, {
  <span class="k">partnerId</span>: <span class="s">'파트너 ID'</span>,
  <span class="c">// 2a. 로그인 사용자: 회원 정보와 함께 플레이어 실행</span>
  <span class="c">// 2b. 로그인 하지 않은 상태: auth 를 넣지 않아 게스트로 실행</span>
  ...(member ? { <span class="k">auth</span>: { <span class="k">member</span>: { <span class="k">memberId</span>: member.id, <span class="k">nickname</span>: member.nickname } } } : {}),
});</pre>
        </div>

        <div class="note-warn">
          ⚠️ <span><strong>보안 주의</strong> — 간편 인증은 클라이언트에서 회원 ID를 직접 전달하므로 임의의 ID로 악용될 수 있습니다.</span>
        </div>

        <div class="note-warn">
          ⚠️ <span>로그인 하지 않은 상태에서는 <code>auth</code>를 넣지 마세요. <code>memberId</code> · <code>nickname</code>이 비면 <code>INVALID_OPTIONS</code> 오류로 플레이어를 띄우지 않습니다. 로그아웃은 <a class="sl-link" href="/docs/saucelive-player-web-library-authentication-logout">로그아웃 처리</a>를 따르세요.</span>
        </div>

        <div class="subsection-title">페이지를 옮기지 않고 로그인할 때</div>
        <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;">
          로그인을 마친 뒤 <code>auth.member</code>와 같은 값으로 <code>logInMember</code> 명령을 호출하세요.
        </p>
        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">JavaScript</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre>SauceLive.<span class="fn">Player</span>(<span class="s">'logInMember'</span>, { <span class="k">memberId</span>: <span class="s">'고객사 회원 고유 ID'</span>, <span class="k">nickname</span>: <span class="s">'채팅에 표시될 닉네임'</span> });</pre>
        </div>

        <div class="divider" style="margin: 24px 0;"></div>

        <div class="subsection-title">⬆ JWT 인증으로 전환이 필요한 경우</div>
        <p style="font-size:.88rem;color:var(--text-mid);line-height:1.7;margin-bottom:12px;">아래 상황이면 JWT 인증으로 전환하세요.</p>
        <div class="upgrade-triggers">
          <div class="upgrade-trigger">
            <div class="ut-icon">🚨</div>
            <div class="ut-text"><strong>타인 ID 악용 신고가 발생했을 때</strong> — memberId를 임의로 바꿀 수 있습니다.</div>
          </div>
          <div class="upgrade-trigger">
            <div class="ut-icon">🛒</div>
            <div class="ut-text"><strong>쿠폰·리워드 발급과 연계해 실제 비용이 발생하는 기능을 붙일 때</strong> — 위변조된 ID로 중복 수령할 수 있습니다.</div>
          </div>
        </div>
        <div class="note-info" style="margin-top:12px;">
          📘 <span><strong>간편 인증 → JWT 전환.</strong> <code>auth: { member }</code>를 <code>auth: { token }</code>으로, <code>logInMember</code>를 <code>logIn</code>으로 바꾸고, 서버에서 JWT를 발급해 전달합니다.</span>
        </div>
      </div>

<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-library-authentication-jwt" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🔐 JWT 인증 — 서버에서 서명한 토큰으로 위변조 막기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
