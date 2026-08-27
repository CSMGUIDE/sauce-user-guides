---
title: 사용자 인증
excerpt: '소스라이브 플레이어는 네 가지 인증 방식을 지원합니다. 서비스 단계와 보안 요구사항에 따라 적합한 방식을 선택하세요. 대부분의 실제 서비스에는 **JWT 인증**을 권장합니다.'
icon: 🔐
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
<title>사용자 인증 — 소스라이브 플레이어</title>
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
    <div class="meta-chip"><span>⏱</span> 예상 소요 시간: 10~30분 (인증 방식에 따라 상이)</div>

    <div class="meta-chip"><span>📋</span> 사전 조건: 라이브러리 설치 및 플레이어 실행 확인</div>
</div>

<!-- 인증 방식 선택 도우미 -->
<div class="section">
  <div class="section-title">인증 방식 선택 도우미</div>
  <p class="section-sub">상황에 맞게 선택하면 적합한 인증 방식이 나옵니다.</p>

  <div class="wizard" id="auth-wizard">
    <div class="wiz-progress">
      <div class="wiz-step-dot active" id="dot-1">1</div>
      <div class="wiz-step-line"></div>
      <div class="wiz-step-dot" id="dot-2">2</div>
      <div class="wiz-step-line"></div>
      <div class="wiz-step-dot" id="dot-3">3</div>
      <div class="wiz-step-line"></div>
      <div class="wiz-step-dot" id="dot-4">4</div>
    </div>

    <!-- Q1 -->
    <div class="wiz-question" id="wiz-q1">
      <div class="wiz-q-text">지금 어떤 단계인가요?</div>
      <div class="wiz-options">
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-1').classList.replace('active','done');d.getElementById('wiz-q1').style.display='none';d.getElementById('res-guest').style.display='block'})()">
          <span class="wiz-btn-emoji">🧪</span>
          <span class="wiz-btn-label">빠른 테스트</span>
          <span class="wiz-btn-sub">일단 플레이어가 동작하는지 확인하고 싶다</span>
        </button>
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-1').classList.replace('active','done');d.getElementById('wiz-q1').style.display='none';d.getElementById('dot-2').classList.add('active');d.getElementById('wiz-q2').style.display='block'})()">
          <span class="wiz-btn-emoji">🏪</span>
          <span class="wiz-btn-label">실제 서비스 연동</span>
          <span class="wiz-btn-sub">실제 쇼핑몰에 연동할 계획이다</span>
        </button>
      </div>
    </div>

    <!-- Q2 -->
    <div class="wiz-question" id="wiz-q2" style="display:none;">
      <div class="wiz-q-text">채팅·쿠폰·리워드 등 회원 기능이 필요한가요?</div>
      <div class="wiz-options">
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-2').classList.replace('active','done');d.getElementById('wiz-q2').style.display='none';d.getElementById('res-guest').style.display='block'})()">
          <span class="wiz-btn-emoji">📺</span>
          <span class="wiz-btn-label">시청만으로 충분</span>
          <span class="wiz-btn-sub">로그인 없이 라이브만 보여주면 된다</span>
        </button>
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-2').classList.replace('active','done');d.getElementById('wiz-q2').style.display='none';d.getElementById('dot-3').classList.add('active');d.getElementById('wiz-q3').style.display='block'})()">
          <span class="wiz-btn-emoji">💬</span>
          <span class="wiz-btn-label">회원 기능 필요</span>
          <span class="wiz-btn-sub">채팅, 쿠폰, 리워드 중 하나 이상 사용한다</span>
        </button>
      </div>
    </div>

    <!-- Q3 -->
    <div class="wiz-question" id="wiz-q3" style="display:none;">
      <div class="wiz-q-text">로그인을 어떻게 처리하고 싶은가요?</div>
      <div class="wiz-options">
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-3').classList.replace('active','done');d.getElementById('wiz-q3').style.display='none';d.getElementById('dot-4').classList.add('active');d.getElementById('wiz-q4').style.display='block'})()">
          <span class="wiz-btn-emoji">🔗</span>
          <span class="wiz-btn-label">자사몰 로그인 연동</span>
          <span class="wiz-btn-sub">자사몰의 기존 로그인 시스템과 직접 연결한다</span>
        </button>
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-3').classList.replace('active','done');d.getElementById('wiz-q3').style.display='none';d.getElementById('res-inplayer').style.display='block'})()">
          <span class="wiz-btn-emoji">🪟</span>
          <span class="wiz-btn-label">플레이어 안에서 처리</span>
          <span class="wiz-btn-sub">플레이어 내 로그인 모달로 처리한다 (고객성공팀 설정 필요)</span>
        </button>
      </div>
    </div>

    <!-- Q4 -->
    <div class="wiz-question" id="wiz-q4" style="display:none;">
      <div class="wiz-q-text">서버에서 JWT 토큰을 발급할 수 있나요?</div>
      <div class="wiz-options">
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-4').classList.replace('active','done');d.getElementById('wiz-q4').style.display='none';d.getElementById('res-jwt').style.display='block'})()">
          <span class="wiz-btn-emoji">⚙️</span>
          <span class="wiz-btn-label">가능하다</span>
          <span class="wiz-btn-sub">백엔드 서버가 있고 JWT 발급 구현이 가능하다</span>
        </button>
        <button class="wiz-btn" onclick="(function(){var d=document;d.getElementById('dot-4').classList.replace('active','done');d.getElementById('wiz-q4').style.display='none';d.getElementById('res-simple').style.display='block'})()">
          <span class="wiz-btn-emoji">🏗️</span>
          <span class="wiz-btn-label">어렵다 / 웹빌더 사용 중</span>
          <span class="wiz-btn-sub">서버 구현이 어렵거나 카페24 등 웹빌더를 사용한다</span>
        </button>
      </div>
    </div>

    <!-- 결과: 게스트 모드 -->
    <div class="wiz-result" id="res-guest" style="display:none;">
      <div class="wiz-result-inner guest-result">
        <div class="wiz-result-top">
          <span class="wiz-result-emoji">👤</span>
          <div>
            <div class="wiz-result-label">추천 인증 방식</div>
            <div class="wiz-result-title">게스트 모드</div>
          </div>
        </div>
        <p class="wiz-result-reason">회원 기능 없이 플레이어만 실행합니다. 별도 인증 코드 없이 <code>setInit()</code>과 <code>load()</code>만으로 동작합니다.</p>
        <div class="wiz-result-actions">
          <button class="wiz-goto-btn" onclick="(function(){var d=document;var r=d.getElementById('tab-guest');if(r)r.checked=true;d.querySelectorAll('.tab-wrap .tab-label').forEach(function(l){l.classList.toggle('is-active',l.getAttribute('for')==='tab-guest')});d.querySelectorAll('.tab-wrap .panel').forEach(function(p){p.style.display=p.id==='p-guest'?'block':'none'});var w=d.querySelector('.tab-wrap');if(w)w.scrollIntoView({block:'start'})})()">구현 코드 보기 →</button>
          <button class="wiz-reset-btn" onclick="(function(){var d=document;['wiz-q2','wiz-q3','wiz-q4','res-guest','res-jwt','res-simple','res-inplayer'].forEach(function(id){d.getElementById(id).style.display='none'});d.getElementById('wiz-q1').style.display='block';['dot-1','dot-2','dot-3','dot-4'].forEach(function(id,i){d.getElementById(id).className='wiz-step-dot'+(i===0?' active':'')})})()">다시 선택</button>
        </div>

      </div>
    </div>

    <!-- 결과: JWT -->
    <div class="wiz-result" id="res-jwt" style="display:none;">
      <div class="wiz-result-inner jwt-result">
        <div class="wiz-result-top">
          <span class="wiz-result-emoji">🔐</span>
          <div>
            <div class="wiz-result-label">추천 인증 방식 <span class="wiz-rec-badge">권장</span></div>
            <div class="wiz-result-title">JWT 인증</div>
          </div>
        </div>
        <p class="wiz-result-reason">서버에서 서명된 토큰으로 사용자를 인증합니다. ID 위변조를 방지하고 채팅·쿠폰·리워드를 안전하게 사용할 수 있습니다.</p>
        <div class="wiz-result-actions">
          <button class="wiz-goto-btn" onclick="(function(){var d=document;var r=d.getElementById('tab-jwt');if(r)r.checked=true;d.querySelectorAll('.tab-wrap .tab-label').forEach(function(l){l.classList.toggle('is-active',l.getAttribute('for')==='tab-jwt')});d.querySelectorAll('.tab-wrap .panel').forEach(function(p){p.style.display=p.id==='p-jwt'?'block':'none'});var w=d.querySelector('.tab-wrap');if(w)w.scrollIntoView({block:'start'})})()">구현 코드 보기 →</button>
          <button class="wiz-reset-btn" onclick="(function(){var d=document;['wiz-q2','wiz-q3','wiz-q4','res-guest','res-jwt','res-simple','res-inplayer'].forEach(function(id){d.getElementById(id).style.display='none'});d.getElementById('wiz-q1').style.display='block';['dot-1','dot-2','dot-3','dot-4'].forEach(function(id,i){d.getElementById(id).className='wiz-step-dot'+(i===0?' active':'')})})()">다시 선택</button>
        </div>
      </div>
    </div>

    <!-- 결과: 간편 인증 -->
    <div class="wiz-result" id="res-simple" style="display:none;">
      <div class="wiz-result-inner simple-result">
        <div class="wiz-result-top">
          <span class="wiz-result-emoji">🪪</span>
          <div>
            <div class="wiz-result-label">추천 인증 방식</div>
            <div class="wiz-result-title">간편 인증</div>
          </div>
        </div>
        <p class="wiz-result-reason">서버 구현 없이 회원 ID와 닉네임을 직접 전달합니다. 보안 강화가 필요해지면 JWT 인증으로 전환합니다.</p>
        <div class="wiz-result-actions">
          <button class="wiz-goto-btn" onclick="(function(){var d=document;var r=d.getElementById('tab-simple');if(r)r.checked=true;d.querySelectorAll('.tab-wrap .tab-label').forEach(function(l){l.classList.toggle('is-active',l.getAttribute('for')==='tab-simple')});d.querySelectorAll('.tab-wrap .panel').forEach(function(p){p.style.display=p.id==='p-simple'?'block':'none'});var w=d.querySelector('.tab-wrap');if(w)w.scrollIntoView({block:'start'})})()">구현 코드 보기 →</button>
          <button class="wiz-reset-btn" onclick="(function(){var d=document;['wiz-q2','wiz-q3','wiz-q4','res-guest','res-jwt','res-simple','res-inplayer'].forEach(function(id){d.getElementById(id).style.display='none'});d.getElementById('wiz-q1').style.display='block';['dot-1','dot-2','dot-3','dot-4'].forEach(function(id,i){d.getElementById(id).className='wiz-step-dot'+(i===0?' active':'')})})()">다시 선택</button>
        </div>
      </div>
    </div>

    <!-- 결과: 플레이어 내 로그인 -->
    <div class="wiz-result" id="res-inplayer" style="display:none;">
      <div class="wiz-result-inner inplayer-result">
        <div class="wiz-result-top">
          <span class="wiz-result-emoji">🪟</span>
          <div>
            <div class="wiz-result-label">추천 인증 방식</div>
            <div class="wiz-result-title">플레이어 내 로그인</div>
          </div>
        </div>
        <p class="wiz-result-reason">플레이어 내 모달로 로그인을 처리합니다. 별도 개발 코드 없이 동작하지만, 사용 전 <strong>고객성공팀 설정이 필요</strong>합니다.</p>
        <div class="wiz-result-actions">
          <button class="wiz-goto-btn" onclick="(function(){var d=document;var r=d.getElementById('tab-inplayer');if(r)r.checked=true;d.querySelectorAll('.tab-wrap .tab-label').forEach(function(l){l.classList.toggle('is-active',l.getAttribute('for')==='tab-inplayer')});d.querySelectorAll('.tab-wrap .panel').forEach(function(p){p.style.display=p.id==='p-inplayer'?'block':'none'});var w=d.querySelector('.tab-wrap');if(w)w.scrollIntoView({block:'start'})})()">구현 코드 보기 →</button>
          <button class="wiz-reset-btn" onclick="(function(){var d=document;['wiz-q2','wiz-q3','wiz-q4','res-guest','res-jwt','res-simple','res-inplayer'].forEach(function(id){d.getElementById(id).style.display='none'});d.getElementById('wiz-q1').style.display='block';['dot-1','dot-2','dot-3','dot-4'].forEach(function(id,i){d.getElementById(id).className='wiz-step-dot'+(i===0?' active':'')})})()">다시 선택</button>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ② 인증 방식 비교 -->
<div class="section">
  <div class="section-title">인증 방식 비교</div>
  <p class="section-sub">네 가지 방식의 기능과 제약입니다.</p>

  <div class="table-scroll">
  <table class="compare-table">
    <thead>
      <tr>
        <th></th>
        <th class="brand" id="jwt">
          <span class="ct-head"><span class="ct-emoji">🔐</span><span class="ct-name">JWT 인증</span><span class="ct-rec">권장</span></span>
          <span class="ct-desc">서버에서 서명된 토큰으로 인증. ID 위변조 방지 및 보안 강화.</span>
        </th>
        <th>
          <span class="ct-head"><span class="ct-emoji">🪪</span><span class="ct-name">간편 인증</span></span>
          <span class="ct-desc">회원 ID·닉네임을 직접 전달. 서버 구현 없이 빠르게 시작.</span>
        </th>
        <th>
          <span class="ct-head"><span class="ct-emoji">👤</span><span class="ct-name">게스트 모드</span></span>
          <span class="ct-desc">사용자 정보 없이 플레이어만 실행. 별도 인증 불필요.</span>
        </th>
        <th>
          <span class="ct-head"><span class="ct-emoji">🪟</span><span class="ct-name">플레이어 내 로그인</span></span>
          <span class="ct-desc">로그인 필요 시 플레이어 내 모달로 처리. 개발 코드 불필요.</span>
        </th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>채팅 참여</td>
        <td><span class="dot-yes">✓ 가능</span></td>
        <td><span class="dot-yes">✓ 가능</span></td>
        <td><span class="dot-no">제한</span></td>
        <td><span class="dot-yes">✓ 가능</span></td>
      </tr>
      <tr>
        <td>ID 위변조 방지</td>
        <td><span class="dot-yes">✓ 지원</span></td>
        <td><span class="dot-no">✗ 미지원</span></td>
        <td><span class="dot-no">—</span></td>
        <td><span class="dot-yes">✓ 지원</span></td>
      </tr>
      <tr>
        <td>서버 구현 필요</td>
        <td><span class="dot-yes">필요</span></td>
        <td>불필요</td>
        <td>불필요</td>
        <td>불필요</td>
      </tr>
      <tr>
        <td>구현 난이도</td>
        <td>보통</td>
        <td>쉬움</td>
        <td>매우 쉬움</td>
        <td>매우 쉬움</td>
      </tr>
    </tbody>
  </table>
  </div>
</div>

<div class="section">
  <div class="section-title">로그인 모달 화면</div>
  <p class="section-sub">사용하는 인증 방식에 따라 플레이어에 표시되는 모달이 다릅니다.</p>
  <div class="sl-shot" style="display:flex;gap:18px;align-items:stretch;flex-wrap:wrap;margin:14px 0;">
    <div style="flex:1 1 240px;display:flex;flex-direction:column;border:1px solid var(--border);border-radius:12px;background:var(--bg);padding:16px;">
      <div style="font-size:.8rem;font-weight:700;margin-bottom:12px;color:var(--dev);">자사몰 로그인 연동 방식</div>
      <div style="flex:1;display:flex;align-items:center;justify-content:center;">
        <img src="data:image/png;base64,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" alt="자사몰 로그인 연동 방식 — 로그인 안내 모달" style="max-width:100%;height:auto;border-radius:10px;box-shadow:0 4px 14px rgba(26,35,50,.12);display:block;">
      </div>
      <div style="margin-top:10px;font-size:.8rem;color:var(--text-mid);font-weight:600;text-align:center;">로그인 안내 모달</div>
    </div>
    <div style="flex:1 1 240px;display:flex;flex-direction:column;border:1px solid var(--border);border-radius:12px;background:var(--bg);padding:16px;">
      <div style="font-size:.8rem;font-weight:700;margin-bottom:12px;color:var(--brand);">플레이어 내 로그인 방식</div>
      <div style="flex:1;display:flex;align-items:center;justify-content:center;">
        <img src="data:image/png;base64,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" alt="플레이어 내 로그인 — 채팅 닉네임 설정 모달" style="max-width:100%;height:auto;border-radius:10px;box-shadow:0 4px 14px rgba(26,35,50,.12);display:block;">
      </div>
      <div style="margin-top:10px;font-size:.8rem;color:var(--text-mid);font-weight:600;text-align:center;">채팅 닉네임 설정 모달</div>
    </div>
  </div>
</div>

<div class="divider"></div>

<!-- ③ 인증 방식별 구현 코드 -->
<div class="section">
  <div class="section-title">인증 방식별 구현 코드</div>
  <p class="section-sub">적용할 인증 방식의 탭을 선택하세요.</p>

  <div class="tab-wrap">
    <input type="radio" name="auth" id="tab-guest" checked>
    <input type="radio" name="auth" id="tab-simple">
    <input type="radio" name="auth" id="tab-jwt">
    <input type="radio" name="auth" id="tab-inplayer">

    <div class="tabs">
      <label class="tab-label is-active" for="tab-guest" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=t.parentElement.querySelector('.panels');if(!pc)return;pc.querySelectorAll('.panel').forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">👤 게스트 모드</label>
      <label class="tab-label" for="tab-simple" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=t.parentElement.querySelector('.panels');if(!pc)return;pc.querySelectorAll('.panel').forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">🪪 간편 인증</label>
      <label class="tab-label" for="tab-jwt" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=t.parentElement.querySelector('.panels');if(!pc)return;pc.querySelectorAll('.panel').forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">🔐 JWT 인증</label>
      <label class="tab-label" for="tab-inplayer" onclick="(function(b){var t=b.parentElement,ls=t.querySelectorAll('.tab-label'),idx=Array.prototype.indexOf.call(ls,b);ls.forEach(function(l,i){l.classList.toggle('is-active',i===idx)});var pc=t.parentElement.querySelector('.panels');if(!pc)return;pc.querySelectorAll('.panel').forEach(function(p,i){p.style.display=i===idx?'block':'none'})})(this)">🪟 플레이어 내 로그인</label>
    </div>

    <div class="panels">

      <!-- 게스트 모드 패널 -->
      <div class="panel" id="p-guest" style="display:block;">
        <div class="fit-callout guest-fit">
          💡 <span><strong>이 방식이 적합한 상황</strong> — 로그인 없이 공개 라이브를 운영할 때. 채팅·쿠폰·리워드 등 회원 기능이 필요하다면 간편 인증 또는 JWT 인증으로 전환하세요.</span>
        </div>
        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">HTML — 게스트 모드</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre><span class="t">&lt;div</span> <span class="k">id</span><span class="p">=</span><span class="s">'sauce_live'</span><span class="t">&gt;&lt;/div&gt;</span>
<span class="t">&lt;script</span> <span class="k">type</span><span class="p">=</span><span class="s">"text/javascript"</span>
        <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
  window.SauceLiveLib.<span class="fn">load</span>(); <span class="c">// 기본 컨테이너 ID: 'sauce_live'</span>
<span class="t">&lt;/script&gt;</span></pre>
        </div>
      </div>

      <!-- 간편 인증 패널 -->
      <div class="panel" id="p-simple">
        <div class="fit-callout simple-fit">
          ⚡ <span><strong>이 방식이 적합한 상황</strong> — JWT 서버 구현이 어렵거나 웹빌더 연동을 시도할 때.</span>
        </div>

        <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;">
          <code>setMemberObject()</code>로 회원 ID와 닉네임을 플레이어에 직접 전달합니다.
          서버 구현 없이 빠르게 적용할 수 있지만, 클라이언트에서 ID를 직접 전달하므로 위변조 방지가 되지 않습니다.
        </p>

        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">HTML — 간편 인증</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre><span class="t">&lt;div</span> <span class="k">id</span><span class="p">=</span><span class="s">'sauce_live'</span><span class="t">&gt;&lt;/div&gt;</span>
<span class="t">&lt;script</span> <span class="k">type</span><span class="p">=</span><span class="s">"text/javascript"</span>
        <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
  window.SauceLiveLib.<span class="fn">setMemberObject</span>({
    <span class="k">memberId</span>: <span class="s">'고객사 회원 고유 ID'</span>,  <span class="c">// 필수</span>
    <span class="k">nickName</span>: <span class="s">'채팅에 표시될 닉네임'</span>, <span class="c">// 필수</span>
    <span class="k">age</span>: <span class="s">'20'</span>,      <span class="c">// 선택 (통계용: 10, 20, 30, 40, 50, 60)</span>
    <span class="k">gender</span>: <span class="s">'m'</span>,   <span class="c">// 선택 (통계용: 'm' 남성, 'w' 여성)</span>
  });
  window.SauceLiveLib.<span class="fn">load</span>();
<span class="t">&lt;/script&gt;</span></pre>
        </div>

        <div class="table-scroll">
        <table class="param-table">
          <thead>
            <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
          </thead>
          <tbody>
            <tr><td>memberId</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>고객사 고유 회원 ID</td></tr>
            <tr><td>nickName</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>채팅창에 표시되는 닉네임</td></tr>
            <tr><td>memberType</td><td>"0" | "1"</td><td><span class="opt-badge">선택</span></td><td>—</td><td>회원 구분. <code>"1"</code> = 회원, <code>"0"</code> = 비회원</td></tr>
            <tr><td>age</td><td>String</td><td><span class="opt-badge">선택</span></td><td>—</td><td>통계 데이터 수집용 나이대. (예: <code>'10'</code>, <code>'20'</code>, <code>'30'</code> …)</td></tr>
            <tr><td>gender</td><td>String</td><td><span class="opt-badge">선택</span></td><td>—</td><td>통계 데이터 수집용 성별. <code>'m'</code> 남성, <code>'w'</code> 여성</td></tr>
          </tbody>
        </table>
        </div>

        <div class="subsection-title">로그인 상태에 따른 분기 처리 예시</div>
        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">JavaScript</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre><span class="c">// 1. 고객사 API로 로그인 회원 정보를 조회합니다</span>
const response = await <span class="fn">fetch</span>(<span class="s">\`YOUR_MEMBER_API\`</span>);
const { memberId, nickName } = await response.<span class="fn">json</span>();

<span class="c">// 2. URL 파라미터에서 라이브 ID를 가져옵니다</span>
const params = <span class="k">new</span> <span class="fn">URLSearchParams</span>(window.location.search);
const broadcastId = params.<span class="fn">get</span>(<span class="s">'broadcastId'</span>);

if (memberId && broadcastId) {
  <span class="c">// 3a. 로그인 사용자: 회원 정보와 함께 플레이어 실행</span>
  window.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId });
  window.SauceLiveLib.<span class="fn">setMemberObject</span>({ memberId, nickName });
  window.SauceLiveLib.<span class="fn">load</span>();
} else if (broadcastId) {
  <span class="c">// 3b. 게스트: 인증 없이 플레이어 실행</span>
  window.SauceLiveLib.<span class="fn">setInit</span>({ broadcastId });
  window.SauceLiveLib.<span class="fn">load</span>();
}</pre>
        </div>

        <div class="note">
          ⚠️ <span><strong>보안 주의</strong> — 간편 인증은 클라이언트에서 회원 ID를 직접 전달하므로 임의의 ID로 악용될 수 있습니다.</span>
        </div>

        <div class="divider" style="margin: 24px 0;"></div>

        <div class="subsection-title">⬆ JWT 인증으로 전환이 필요한 경우</div>
        <p style="font-size:.88rem;color:var(--text-mid);line-height:1.7;margin-bottom:12px;">간편 인증으로 시작했더라도 아래 상황에서는 JWT 인증으로 전환이 필요합니다.</p>
        <div class="upgrade-triggers">
          <div class="upgrade-trigger">
            <div class="ut-icon">🚨</div>
            <div class="ut-text"><strong>타인 ID 악용 신고가 발생했을 때</strong> — 간편 인증은 클라이언트에서 memberId를 임의로 조작할 수 있습니다.</div>
          </div>
          <div class="upgrade-trigger">
            <div class="ut-icon">🛒</div>
            <div class="ut-text"><strong>쿠폰·리워드 발급과 연계해 실제 비용이 발생하는 기능을 붙일 때</strong> — 위변조된 ID로 중복 수령이 가능하므로 JWT 인증이 필요합니다.</div>
          </div>
        </div>
        <div class="note-green" style="margin-top:12px;">
          🔄 <span><strong>간편 인증 → JWT 전환.</strong> <code>setMemberObject()</code>를 <code>setMemberToken()</code>으로 교체하고, 서버에서 JWT를 발급해 전달합니다. 나머지 코드는 그대로 유지됩니다.</span>
        </div>
      </div>

      <!-- JWT 인증 패널 -->
      <div class="panel" id="p-jwt">
        <div class="fit-callout jwt-fit">
          🔐 <span><strong>이 방식이 적합한 상황</strong> — 채팅·쿠폰·리워드 등 회원 기능을 모두 활용하는 경우, ID 위변조·악용 방지가 필요한 경우. <strong>대부분의 실제 서비스에는 JWT 인증을 권장합니다.</strong></span>
        </div>

        <div class="note-warn" style="margin-bottom:16px;">
          🔑 <span><strong>사전 조건 — PEM 키(RS256 개인키) 발급 필요</strong><br>
          JWT 인증은 소스라이브가 발급한 RS256 개인키(PEM)로 토큰에 서명해야 합니다.
          아직 발급받지 않았다면 <strong>고객성공팀에 문의</strong>하여 PEM 키를 먼저 발급받으세요.
          발급받은 키는 반드시 <strong>서버에서만</strong> 보관하고, 클라이언트 코드에 포함하지 마세요.</span>
        </div>

        <p style="font-size:.92rem;color:var(--text-mid);margin-bottom:16px;line-height:1.7;">
          서버에서 발급한 JWT 토큰을 <code>setMemberToken()</code>으로 전달합니다.
          토큰은 서버에서만 생성되므로 ID 위변조를 방지할 수 있습니다.
          JWT 토큰 생성 방법은 <a class="sl-link" href="https://docs.sauce.im/reference/saucelive-auth-create-jwt">JWT 토큰 생성 가이드</a>에 있습니다.
        </p>

        <div class="code-block">
          <div class="code-header">
            <span class="code-lang">HTML — JWT 인증</span>
            <button class="copy-btn" onclick="(function(b){var p=b.closest('.code-block').querySelector('pre');if(!p)return;var t=p.innerText;var f=function(m,c){b.textContent=m;if(c)b.classList.add(c);setTimeout(function(){b.textContent='복사';b.classList.remove(c)},2000)};navigator.clipboard.writeText(t).then(function(){f('복사됨 ✓','copied')},function(){f('복사 실패','error')})})(this)">복사</button>
          </div>
          <pre><span class="t">&lt;div</span> <span class="k">id</span><span class="p">=</span><span class="s">'sauce_live'</span><span class="t">&gt;&lt;/div&gt;</span>
<span class="t">&lt;script</span> <span class="k">type</span><span class="p">=</span><span class="s">"text/javascript"</span>
        <span class="k">src</span><span class="p">=</span><span class="s">"https://player.sauceflex.com/static/js/SauceLiveLib.js"</span><span class="t">&gt;&lt;/script&gt;</span>
<span class="t">&lt;script&gt;</span>
  window.SauceLiveLib.<span class="fn">setInit</span>({ <span class="k">broadcastId</span>: <span class="s">'라이브ID를 입력해주세요'</span> });
  window.SauceLiveLib.<span class="fn">setMemberToken</span>(<span class="s">'서버에서 발급한 JWT 토큰'</span>);
  window.SauceLiveLib.<span class="fn">load</span>();
<span class="t">&lt;/script&gt;</span></pre>
        </div>

        <div class="table-scroll">
        <table class="param-table">
          <thead>
            <tr><th>파라미터</th><th>타입</th><th>필수</th><th>기본값</th><th>설명</th></tr>
          </thead>
          <tbody>
            <tr><td>token</td><td>String</td><td><span class="req">필수</span></td><td>—</td><td>서버에서 RSA Private Key로 서명한 JWT 토큰 (Base64 인코딩)</td></tr>
          </tbody>
        </table>
        </div>

        <div class="note-info">
          ⚡ <span>
            <strong>JWT 토큰 생성 체크리스트</strong><br>
            JWT 토큰 설정 후에도 로그인 하지 않은 상태로 처리되는 경우 아래 항목을 확인하세요.<br><br>
            ① JWT Header에 <code>"typ": "JWT", "alg": "RS256"</code>을 추가했나요?<br>
            ② 발급받은 PEM 키로 토큰을 생성했나요?<br>
            ③ 생성된 토큰을 Base64로 인코딩했나요?<br>
            ④ payload 필수값(<code>partnerId</code>, <code>memberId</code>, <code>nickName</code>, <code>memberType</code>)이 모두 포함되어 있나요?
          </span>
        </div>
      </div>

      <!-- 플레이어 내 로그인 패널 -->
      <div class="panel" id="p-inplayer">
        <div class="fit-callout inplayer-fit">
          🪟 <span><strong>이 방식이 적합한 상황</strong> — 자사몰 로그인 시스템을 플레이어 안에서 직접 처리하고 싶을 때. 게스트가 채팅·쿠폰·리워드 등 로그인이 필요한 기능을 실행하면 자동으로 로그인 모달이 표시됩니다.</span>
        </div>

        <div class="note-warn" style="margin-bottom:20px;">
          ⚙️ <span><strong>사전 조건 — 고객성공팀 설정 필요</strong><br>
          플레이어 내 로그인은 소스라이브 어드민에서 별도 활성화가 필요합니다.
          사용 전에 <strong>고객성공팀에 문의</strong>하여 설정을 먼저 완료하세요.</span>
        </div>

        <div class="section-title" style="margin-bottom:12px;">동작 방식</div>
        <div class="upgrade-triggers">
          <div class="upgrade-trigger">
            <div class="ut-icon">1️⃣</div>
            <div class="ut-text"><strong>로그인 하지 않은 상태에서 로그인이 필요한 기능 실행</strong> — 채팅 참여, 쿠폰 다운로드, 리워드 응모 등을 시도하면 플레이어 내 로그인 모달이 자동으로 표시됩니다.</div>
          </div>
          <div class="upgrade-trigger">
            <div class="ut-icon">2️⃣</div>
            <div class="ut-text"><strong>모달에서 로그인 정보 입력 후 로그인</strong> — 사용자가 로그인 폼에 정보를 입력하고 로그인 버튼을 누르면 인증이 완료됩니다.</div>
          </div>
          <div class="upgrade-trigger">
            <div class="ut-icon">3️⃣</div>
            <div class="ut-text"><strong>로그인 완료 후 기능 사용 가능</strong> — 인증이 완료되면 모달이 닫히고, 로그인이 필요했던 기능을 이어서 사용할 수 있습니다.</div>
          </div>
        </div>

        <div class="note" style="margin-top:20px;">
          ⚠️ <span><strong>지원되지 않는 기능</strong><br>
          상품 찜하기 등 일부 기능은 플레이어 내 로그인에서 사용할 수 없습니다.
          지원 여부가 불확실한 기능이 있다면 <strong>고객성공팀 문의 시 함께 확인</strong>하세요.</span>
        </div>

        <div class="note-info" style="margin-top:16px;">
          💡 <span><strong>개발 코드가 필요하지 않습니다.</strong> 다른 인증 방식(<code>setMemberObject</code>, <code>setMemberToken</code>)을 호출하지 않아도 플레이어가 자동으로 로그인 모달을 처리합니다. 기존 연동 코드 변경 없이 고객성공팀을 통한 설정만으로 활성화됩니다.</span>
        </div>
      </div>

    </div><!-- /panels -->
  </div><!-- /tab-wrap -->
</div>

<div class="divider"></div>
<!-- 다음 페이지 -->
<a href="/docs/saucelive-player-web-library-floating" class="nav-next">
  <div>
    <div class="nav-next-label">다음 단계</div>
    <div class="nav-next-title">🪄 플로팅 플레이어 — 페이지를 이동해도 계속 시청하게 하기</div>
  </div>
  <div class="nav-next-arrow">→</div>
</a>
</div>
</body>
</html>

`}</HTMLBlock>
