<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="CitaDo">
<title>CitaDo.</title>
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
:root {
  --violet: #7C3AED;
  --indigo: #4F46E5;
  --blue: #2563EB;
  --black: #0B0B14;
  --gray-light: #F7F8FF;
  --gray-mid: #E8EAFF;
  --gray-text: #6B7280;
  --white: #FFFFFF;
  --gradient: linear-gradient(135deg, #7C3AED 0%, #4F46E5 50%, #2563EB 100%);
  --gradient-soft: linear-gradient(135deg, rgba(124,58,237,0.1) 0%, rgba(37,99,235,0.1) 100%);
  --shadow-sm: 0 2px 8px rgba(79,70,229,0.12);
  --shadow-md: 0 4px 20px rgba(79,70,229,0.18);
  --shadow-lg: 0 8px 40px rgba(79,70,229,0.24);
  --radius: 16px;
  --radius-sm: 10px;
  --radius-lg: 24px;
}

* { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

body {
  font-family: 'Plus Jakarta Sans', sans-serif;
  background: var(--black);
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  overflow: hidden;
}

/* PHONE WRAPPER */
.phone {
  width: 390px;
  height: 844px;
  background: var(--gray-light);
  border-radius: 44px;
  overflow: hidden;
  position: relative;
  box-shadow: 0 30px 80px rgba(0,0,0,0.5), inset 0 0 0 1px rgba(255,255,255,0.1);
}

@media (max-width: 420px) {
  body { background: var(--gray-light); }
  .phone { width: 100vw; height: 100vh; border-radius: 0; box-shadow: none; }
}

/* SCREEN SYSTEM */
.screen {
  position: absolute;
  inset: 0;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.35s ease, transform 0.35s ease;
  transform: translateX(30px);
  overflow-y: auto;
  overflow-x: hidden;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.screen::-webkit-scrollbar { display: none; }
.screen.active {
  opacity: 1;
  pointer-events: all;
  transform: translateX(0);
}
.screen.slide-back {
  transform: translateX(-30px);
}

/* STATUS BAR */
.status-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 24px 8px;
  font-size: 12px;
  font-weight: 600;
}
.status-time { font-size: 15px; font-weight: 700; }
.status-icons { display: flex; gap: 6px; align-items: center; }
.status-icons span { font-size: 13px; }

/* ===================== SPLASH ===================== */
#splash {
  background: var(--gradient);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  opacity: 1;
  transform: none;
  pointer-events: all;
}
.splash-logo {
  animation: splashPulse 0.6s ease forwards;
}
@keyframes splashPulse {
  0% { transform: scale(0.7); opacity: 0; }
  70% { transform: scale(1.05); }
  100% { transform: scale(1); opacity: 1; }
}
.splash-logo .logo-text {
  font-size: 52px;
  font-weight: 800;
  color: white;
  letter-spacing: -2px;
}
.splash-logo .logo-do { opacity: 0.85; }
.splash-tagline {
  color: rgba(255,255,255,0.75);
  font-size: 13px;
  letter-spacing: 3px;
  font-weight: 600;
  animation: fadeUp 0.8s 0.3s ease both;
}
.splash-dots {
  display: flex; gap: 8px; margin-top: 40px;
  animation: fadeUp 0.8s 0.5s ease both;
}
.splash-dots span {
  width: 8px; height: 8px; border-radius: 50%;
  background: rgba(255,255,255,0.4);
}
.splash-dots span:first-child { background: white; width: 24px; border-radius: 4px; }

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

/* ===================== BIENVENIDA ===================== */
#welcome {
  background: var(--white);
  display: flex;
  flex-direction: column;
}
.welcome-hero {
  background: var(--gradient);
  padding: 60px 28px 48px;
  position: relative;
  overflow: hidden;
}
.welcome-hero::before {
  content: '';
  position: absolute;
  top: -40px; right: -40px;
  width: 200px; height: 200px;
  background: rgba(255,255,255,0.07);
  border-radius: 50%;
}
.welcome-hero::after {
  content: '';
  position: absolute;
  bottom: -60px; left: -20px;
  width: 160px; height: 160px;
  background: rgba(255,255,255,0.05);
  border-radius: 50%;
}
.welcome-logo {
  font-size: 36px;
  font-weight: 800;
  color: white;
  letter-spacing: -1px;
  position: relative;
  z-index: 1;
}
.welcome-logo .dot { color: rgba(255,255,255,0.7); }
.welcome-tagline {
  color: rgba(255,255,255,0.8);
  font-size: 11px;
  letter-spacing: 2.5px;
  font-weight: 600;
  margin-top: 4px;
  position: relative;
  z-index: 1;
}
.welcome-title {
  font-size: 28px;
  font-weight: 800;
  color: white;
  line-height: 1.2;
  margin-top: 28px;
  position: relative;
  z-index: 1;
}
.welcome-title span { opacity: 0.85; }
.welcome-body {
  padding: 32px 28px 40px;
  flex: 1;
}
.welcome-body p {
  color: var(--gray-text);
  font-size: 15px;
  line-height: 1.6;
  margin-bottom: 32px;
}
.welcome-body p strong { color: var(--black); }
.btn-primary {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  padding: 17px;
  background: var(--gradient);
  color: white;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 16px;
  font-weight: 700;
  border: none;
  border-radius: var(--radius);
  cursor: pointer;
  box-shadow: var(--shadow-md);
  transition: transform 0.15s, box-shadow 0.15s;
  margin-bottom: 14px;
}
.btn-primary:active { transform: scale(0.98); box-shadow: var(--shadow-sm); }
.btn-secondary {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  padding: 17px;
  background: var(--gray-light);
  color: var(--black);
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 16px;
  font-weight: 700;
  border: 2px solid var(--gray-mid);
  border-radius: var(--radius);
  cursor: pointer;
  transition: transform 0.15s, background 0.15s;
}
.btn-secondary:active { transform: scale(0.98); background: var(--gray-mid); }
.btn-icon { font-size: 18px; }

/* ===================== LOGIN ===================== */
#login, #login-biz {
  background: var(--white);
}
.login-header {
  background: var(--gradient);
  padding: 50px 28px 36px;
  position: relative;
  overflow: hidden;
}
.login-header::before {
  content: '';
  position: absolute;
  top: -30px; right: -30px;
  width: 150px; height: 150px;
  background: rgba(255,255,255,0.06);
  border-radius: 50%;
}
.back-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  color: rgba(255,255,255,0.85);
  font-size: 14px;
  font-weight: 600;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  font-family: 'Plus Jakarta Sans', sans-serif;
  position: relative;
  z-index: 1;
}
.login-title {
  font-size: 26px;
  font-weight: 800;
  color: white;
  margin-top: 20px;
  position: relative;
  z-index: 1;
}
.login-sub {
  color: rgba(255,255,255,0.75);
  font-size: 14px;
  margin-top: 6px;
  position: relative;
  z-index: 1;
}
.login-body { padding: 28px; }
.form-group { margin-bottom: 18px; }
.form-label {
  display: block;
  font-size: 13px;
  font-weight: 700;
  color: var(--black);
  margin-bottom: 8px;
  letter-spacing: 0.3px;
}
.form-input {
  width: 100%;
  padding: 14px 16px;
  background: var(--gray-light);
  border: 2px solid transparent;
  border-radius: var(--radius-sm);
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 15px;
  color: var(--black);
  outline: none;
  transition: border-color 0.2s;
}
.form-input:focus { border-color: var(--violet); background: white; }
.form-input::placeholder { color: #9CA3AF; }
.divider {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 20px 0;
}
.divider hr { flex: 1; border: none; border-top: 1px solid var(--gray-mid); }
.divider span { color: var(--gray-text); font-size: 13px; font-weight: 500; }
.btn-google {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  width: 100%;
  padding: 15px;
  background: white;
  border: 2px solid var(--gray-mid);
  border-radius: var(--radius-sm);
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 15px;
  font-weight: 600;
  color: var(--black);
  cursor: pointer;
  transition: background 0.15s;
}
.btn-google:active { background: var(--gray-light); }
.google-icon { width: 20px; height: 20px; }

/* ===================== HOME CLIENTE ===================== */
#home-client {
  background: var(--gray-light);
  padding-bottom: 90px;
}
.home-header {
  background: var(--gradient);
  padding: 50px 24px 28px;
  position: relative;
  overflow: hidden;
}
.home-header::before {
  content: '';
  position: absolute;
  top: -50px; right: -50px;
  width: 200px; height: 200px;
  background: rgba(255,255,255,0.06);
  border-radius: 50%;
}
.header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative;
  z-index: 1;
}
.header-logo { font-size: 22px; font-weight: 800; color: white; letter-spacing: -0.5px; }
.header-logo .dot { opacity: 0.7; }
.header-actions { display: flex; gap: 12px; }
.header-btn {
  width: 38px; height: 38px;
  background: rgba(255,255,255,0.15);
  border-radius: 50%;
  border: none;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  color: white;
  transition: background 0.15s;
}
.header-btn:active { background: rgba(255,255,255,0.25); }
.home-greeting {
  color: rgba(255,255,255,0.8);
  font-size: 14px;
  margin-top: 20px;
  position: relative; z-index: 1;
}
.home-question {
  font-size: 22px;
  font-weight: 800;
  color: white;
  margin-top: 4px;
  line-height: 1.25;
  position: relative; z-index: 1;
}
.home-question em { font-style: normal; opacity: 0.85; }
.search-bar {
  display: flex;
  align-items: center;
  gap: 10px;
  background: white;
  border-radius: var(--radius-sm);
  padding: 13px 16px;
  margin-top: 18px;
  position: relative; z-index: 1;
  box-shadow: var(--shadow-sm);
}
.search-bar input {
  flex: 1;
  border: none;
  outline: none;
  font-family: 'Plus Jakarta Sans', sans-serif;
  font-size: 14px;
  color: var(--black);
  background: transparent;
}
.search-bar input::placeholder { color: #9CA3AF; }
.search-icon { color: var(--violet); font-size: 16px; }

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 20px 12px;
}
.section-title { font-size: 16px; font-weight: 800; color: var(--black); }
.section-link { font-size: 13px; font-weight: 600; color: var(--violet); }

/* CATEGORIES */
.categories-scroll {
  display: flex;
  gap: 12px;
  padding: 0 20px 4px;
  overflow-x: auto;
  scrollbar-width: none;
}
.categories-scroll::-webkit-scrollbar { display: none; }
.cat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  flex-shrink: 0;
}
.cat-icon-wrap {
  width: 60px; height: 60px;
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 26px;
  background: white;
  box-shadow: var(--shadow-sm);
  transition: transform 0.15s;
}
.cat-item:active .cat-icon-wrap { transform: scale(0.93); }
.cat-name { font-size: 11px; font-weight: 600; color: var(--gray-text); }
.cat-item.active .cat-icon-wrap { background: var(--gradient); }
.cat-item.active .cat-name { color: var(--violet); }

/* BUSINESS CARDS */
.cards-scroll {
  display: flex;
  gap: 14px;
  padding: 0 20px 4px;
  overflow-x: auto;
  scrollbar-width: none;
}
.cards-scroll::-webkit-scrollbar { display: none; }
.biz-card {
  flex-shrink: 0;
  width: 200px;
  background: white;
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: var(--shadow-sm);
  cursor: pointer;
  transition: transform 0.15s, box-shadow 0.15s;
}
.biz-card:active { transform: scale(0.97); box-shadow: none; }
.biz-card-img {
  width: 100%;
  height: 110px;
  object-fit: cover;
  background: var(--gradient-soft);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  position: relative;
  overflow: hidden;
}
.biz-card-img::after {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--gradient);
  opacity: 0.12;
}
.biz-card-body { padding: 12px; }
.biz-card-name { font-size: 14px; font-weight: 700; color: var(--black); }
.biz-card-cat { font-size: 12px; color: var(--gray-text); margin-top: 2px; }
.biz-card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 8px;
}
.rating {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  font-weight: 700;
  color: var(--black);
}
.rating .star { color: #F59E0B; }
.biz-card-dist { font-size: 11px; color: var(--gray-text); }

/* LIST CARDS */
.list-cards { padding: 0 20px; display: flex; flex-direction: column; gap: 12px; }
.list-card {
  background: white;
  border-radius: var(--radius);
  padding: 14px;
  display: flex;
  gap: 14px;
  align-items: center;
  box-shadow: var(--shadow-sm);
  cursor: pointer;
  transition: transform 0.15s;
}
.list-card:active { transform: scale(0.98); }
.list-card-icon {
  width: 52px; height: 52px;
  border-radius: 14px;
  background: var(--gradient-soft);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 22px;
  flex-shrink: 0;
}
.list-card-info { flex: 1; }
.list-card-name { font-size: 14px; font-weight: 700; color: var(--black); }
.list-card-sub { font-size: 12px; color: var(--gray-text); margin-top: 2px; }
.list-card-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 6px;
}
.tag {
  font-size: 10px;
  font-weight: 700;
  padding: 3px 8px;
  border-radius: 20px;
  background: var(--gradient-soft);
  color: var(--violet);
}

/* BOTTOM NAV */
.bottom-nav {
  position: fixed;
  bottom: 0;
  width: 390px;
  background: white;
  border-top: 1px solid var(--gray-mid);
  display: flex;
  padding: 8px 0 20px;
  z-index: 100;
  box-shadow: 0 -4px 20px rgba(0,0,0,0.06);
}
@media (max-width: 420px) { .bottom-nav { width: 100vw; } }
.nav-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  padding: 6px 0;
  background: none;
  border: none;
  font-family: 'Plus Jakarta Sans', sans-serif;
  transition: transform 0.15s;
}
.nav-item:active { transform: scale(0.92); }
.nav-icon { display:flex; align-items:center; justify-content:center; color: var(--gray-text); width:22px; height:22px; }
.nav-label { font-size: 10px; font-weight: 600; color: var(--gray-text); }
.nav-item.active .nav-icon { color: var(--violet); }
.nav-item.active .nav-label { color: var(--violet); }
.nav-center-btn {
  width: 50px; height: 50px;
  background: var(--gradient);
  border-radius: 50%;
  margin-top: -20px;
  box-shadow: var(--shadow-md);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  color: white;
  border: none;
  cursor: pointer;
  transition: transform 0.15s;
}
.nav-center-btn:active { transform: scale(0.93); }

/* ===================== PERFIL NEGOCIO ===================== */
#biz-profile {
  background: var(--white);
  padding-bottom: 100px;
}
.profile-header {
  position: relative;
}
.profile-cover {
  height: 180px;
  background: var(--gradient);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 60px;
}
.profile-cover::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom, transparent 40%, rgba(0,0,0,0.3));
}
.profile-back {
  position: absolute;
  top: 16px; left: 16px;
  z-index: 2;
  width: 36px; height: 36px;
  background: rgba(0,0,0,0.3);
  border-radius: 50%;
  border: none;
  color: white;
  font-size: 16px;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
}
.profile-info { padding: 16px 20px 0; }
.profile-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}
.profile-name { font-size: 22px; font-weight: 800; color: var(--black); }
.profile-cat { font-size: 13px; color: var(--gray-text); margin-top: 3px; }
.profile-rating-big {
  display: flex;
  align-items: center;
  gap: 6px;
  background: var(--gray-light);
  padding: 6px 12px;
  border-radius: 20px;
}
.profile-rating-big .stars { color: #F59E0B; font-size: 14px; }
.profile-rating-big .score { font-size: 14px; font-weight: 700; color: var(--black); }
.profile-rating-big .count { font-size: 12px; color: var(--gray-text); }
.profile-tags {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-top: 12px;
}
.profile-tag {
  font-size: 11px;
  font-weight: 600;
  padding: 5px 12px;
  border-radius: 20px;
  border: 1.5px solid var(--gray-mid);
  color: var(--gray-text);
}
.profile-tabs {
  display: flex;
  border-bottom: 1px solid var(--gray-mid);
  margin-top: 16px;
  padding: 0 20px;
}
.tab-btn {
  flex: 1;
  padding: 12px 0;
  font-size: 13px;
  font-weight: 700;
  color: var(--gray-text);
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  cursor: pointer;
  font-family: 'Plus Jakarta Sans', sans-serif;
  transition: color 0.2s;
}
.tab-btn.active { color: var(--violet); border-bottom-color: var(--violet); }
.tab-content { display: none; padding: 16px 20px; }
.tab-content.active { display: block; }
.service-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid var(--gray-mid);
  cursor: pointer;
}
.service-item:last-child { border-bottom: none; }
.service-name { font-size: 15px; font-weight: 700; color: var(--black); }
.service-duration { font-size: 12px; color: var(--gray-text); margin-top: 3px; }
.service-price { font-size: 16px; font-weight: 800; color: var(--violet); }
.profile-cta {
  position: fixed;
  bottom: 0;
  width: 390px;
  padding: 16px 20px 32px;
  background: white;
  border-top: 1px solid var(--gray-mid);
  z-index: 10;
}
@media (max-width: 420px) { .profile-cta { width: 100vw; } }

/* ===================== RESERVA STEPS ===================== */
#booking-1, #booking-2, #booking-3, #booking-4, #booking-5 {
  background: var(--white);
}
.booking-header {
  background: var(--gradient);
  padding: 50px 24px 28px;
}
.booking-steps {
  display: flex;
  align-items: center;
  gap: 0;
  margin-top: 20px;
}
.step-dot {
  width: 28px; height: 28px;
  border-radius: 50%;
  background: rgba(255,255,255,0.3);
  display: flex; align-items: center; justify-content: center;
  font-size: 11px; font-weight: 700; color: white;
  flex-shrink: 0;
  transition: background 0.3s;
}
.step-dot.done { background: white; color: var(--violet); }
.step-dot.active { background: white; color: var(--violet); box-shadow: 0 0 0 3px rgba(255,255,255,0.4); }
.step-line {
  flex: 1;
  height: 2px;
  background: rgba(255,255,255,0.3);
}
.step-line.done { background: white; }
.booking-title { font-size: 22px; font-weight: 800; color: white; margin-top: 16px; }
.booking-sub { font-size: 13px; color: rgba(255,255,255,0.75); margin-top: 4px; }
.booking-body { padding: 24px 20px; }

.option-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}
.option-card {
  background: var(--gray-light);
  border: 2px solid transparent;
  border-radius: var(--radius);
  padding: 16px;
  cursor: pointer;
  transition: all 0.2s;
  text-align: center;
}
.option-card:active { transform: scale(0.97); }
.option-card.selected {
  border-color: var(--violet);
  background: white;
  box-shadow: var(--shadow-sm);
}
.option-card .option-icon { font-size: 28px; margin-bottom: 8px; }
.option-card .option-name { font-size: 13px; font-weight: 700; color: var(--black); }
.option-card .option-sub { font-size: 11px; color: var(--gray-text); margin-top: 3px; }
.option-card .option-price { font-size: 14px; font-weight: 800; color: var(--violet); margin-top: 6px; }
.option-card.selected .option-name { color: var(--violet); }

.prof-option {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px;
  background: var(--gray-light);
  border: 2px solid transparent;
  border-radius: var(--radius);
  margin-bottom: 10px;
  cursor: pointer;
  transition: all 0.2s;
}
.prof-option.selected { border-color: var(--violet); background: white; box-shadow: var(--shadow-sm); }
.prof-avatar {
  width: 48px; height: 48px;
  border-radius: 50%;
  background: var(--gradient);
  display: flex; align-items: center; justify-content: center;
  font-size: 20px;
  color: white;
  flex-shrink: 0;
}
.prof-name { font-size: 14px; font-weight: 700; color: var(--black); }
.prof-role { font-size: 12px; color: var(--gray-text); }
.prof-rating { font-size: 11px; color: var(--gray-text); margin-top: 2px; }
.prof-rating .star { color: #F59E0B; }

/* Calendar */
.calendar { background: var(--gray-light); border-radius: var(--radius); padding: 16px; }
.cal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}
.cal-month { font-size: 16px; font-weight: 700; color: var(--black); }
.cal-nav { background: none; border: none; font-size: 16px; cursor: pointer; color: var(--violet); padding: 4px 8px; }
.cal-days-header {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
  margin-bottom: 6px;
}
.cal-day-name { text-align: center; font-size: 11px; font-weight: 600; color: var(--gray-text); }
.cal-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 4px;
}
.cal-day {
  aspect-ratio: 1;
  display: flex; align-items: center; justify-content: center;
  border-radius: 50%;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  color: var(--black);
  transition: all 0.15s;
}
.cal-day:active { transform: scale(0.9); }
.cal-day.empty { cursor: default; }
.cal-day.past { color: #D1D5DB; cursor: default; }
.cal-day.available:hover { background: var(--gradient-soft); }
.cal-day.selected { background: var(--gradient); color: white; box-shadow: var(--shadow-sm); }
.cal-day.today { border: 2px solid var(--violet); }

/* Time slots */
.time-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.time-slot {
  padding: 12px 8px;
  background: var(--gray-light);
  border: 2px solid transparent;
  border-radius: var(--radius-sm);
  text-align: center;
  font-size: 13px;
  font-weight: 700;
  color: var(--black);
  cursor: pointer;
  transition: all 0.15s;
}
.time-slot:active { transform: scale(0.95); }
.time-slot.selected { border-color: var(--violet); background: white; color: var(--violet); box-shadow: var(--shadow-sm); }
.time-slot.unavailable { color: #D1D5DB; cursor: default; background: #F9F9F9; }

/* Confirm summary */
.confirm-card {
  background: var(--gray-light);
  border-radius: var(--radius);
  padding: 20px;
  margin-bottom: 20px;
}
.confirm-row {
  display: flex;
  justify-content: space-between;
  padding: 10px 0;
  border-bottom: 1px solid var(--gray-mid);
}
.confirm-row:last-child { border-bottom: none; }
.confirm-label { font-size: 13px; color: var(--gray-text); }
.confirm-value { font-size: 13px; font-weight: 700; color: var(--black); }
.confirm-value.price { color: var(--violet); font-size: 16px; }

/* ===================== CONFIRMACIÓN ANIMADA ===================== */
#booking-success {
  background: var(--white);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 28px;
}
/* Logo CitaDo SVG inline en pantalla de éxito */
.success-logo-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 32px;
  position: relative;
}
.success-logo-text {
  animation: successLogoIn 0.5s cubic-bezier(0.34,1.4,0.64,1) both;
}
@keyframes successLogoIn {
  0% { opacity:0; transform: scale(0.7) translateY(10px); }
  100% { opacity:1; transform: scale(1) translateY(0); }
}
/* El punto sale del logo, crece, se convierte en círculo con check */
.success-dot-anim {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 12px;
  width: 100px;
  height: 100px;
}
.success-dot-circle {
  width: 100px; height: 100px;
  border-radius: 50%;
  background: var(--gradient);
  display: flex; align-items: center; justify-content: center;
  animation: dotGrow 0.6s 0.45s cubic-bezier(0.34,1.56,0.64,1) both;
  box-shadow: 0 8px 32px rgba(124,58,237,0.4);
}
@keyframes dotGrow {
  0%  { width:14px; height:14px; border-radius:50%; opacity:0.3; transform:translateY(-20px); }
  40% { width:110px; height:110px; border-radius:50%; opacity:1; }
  70% { width:96px; height:96px; }
  100%{ width:100px; height:100px; border-radius:50%; opacity:1; transform:translateY(0); }
}
.success-check-svg {
  opacity: 0;
  animation: checkIn 0.4s 1.0s cubic-bezier(0.34,1.4,0.64,1) both;
}
@keyframes checkIn {
  0%  { opacity:0; transform: scale(0) rotate(-30deg); }
  100%{ opacity:1; transform: scale(1) rotate(0deg); }
}
/* Pulse ring */
.success-dot-circle::after {
  content:'';
  position:absolute;
  inset:-6px;
  border-radius:50%;
  border: 3px solid rgba(124,58,237,0.3);
  animation: ringPulse 1.2s 1.1s ease-out both;
}
@keyframes ringPulse {
  0%  { opacity:1; inset:-6px; }
  100%{ opacity:0; inset:-24px; }
}
.success-title {
  font-size: 28px;
  font-weight: 800;
  color: var(--black);
  text-align: center;
  animation: fadeUp 0.5s 1.1s ease both;
}
.success-sub {
  font-size: 15px;
  color: var(--gray-text);
  text-align: center;
  margin-top: 10px;
  line-height: 1.6;
  animation: fadeUp 0.5s 1.2s ease both;
}
.success-card {
  width: 100%;
  background: var(--gray-light);
  border-radius: var(--radius-lg);
  padding: 20px;
  margin-top: 28px;
  animation: fadeUp 0.5s 1.3s ease both;
}
.success-card-row {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 0;
  border-bottom: 1px solid var(--gray-mid);
}
.success-card-row:last-child { border-bottom: none; }
.success-icon { font-size: 20px; width: 36px; text-align: center; }
.success-info .label { font-size: 11px; color: var(--gray-text); font-weight: 600; }
.success-info .value { font-size: 14px; font-weight: 700; color: var(--black); }
.confetti {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}
.confetti-piece {
  position: absolute;
  width: 8px; height: 8px;
  border-radius: 2px;
  animation: confettiFall 2s ease-in forwards;
}
@keyframes confettiFall {
  0% { transform: translateY(-20px) rotate(0deg); opacity: 1; }
  100% { transform: translateY(900px) rotate(720deg); opacity: 0; }
}

/* ===================== MIS CITAS ===================== */
#my-appointments {
  background: var(--gray-light);
  padding-bottom: 90px;
}
.appt-tabs {
  display: flex;
  background: white;
  padding: 8px 20px;
  gap: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}
.appt-tab {
  flex: 1;
  padding: 10px;
  border-radius: var(--radius-sm);
  font-size: 13px;
  font-weight: 700;
  color: var(--gray-text);
  background: var(--gray-light);
  border: none;
  cursor: pointer;
  font-family: 'Plus Jakarta Sans', sans-serif;
  transition: all 0.2s;
}
.appt-tab.active { background: var(--gradient); color: white; }
.appt-list { padding: 16px 20px; display: flex; flex-direction: column; gap: 12px; }
.appt-card {
  background: white;
  border-radius: var(--radius);
  padding: 16px;
  box-shadow: var(--shadow-sm);
  display: flex;
  gap: 14px;
  align-items: flex-start;
}
.appt-date-col {
  background: var(--gradient);
  border-radius: 10px;
  padding: 10px;
  text-align: center;
  min-width: 48px;
  flex-shrink: 0;
}
.appt-day { font-size: 20px; font-weight: 800; color: white; line-height: 1; }
.appt-month { font-size: 10px; font-weight: 600; color: rgba(255,255,255,0.8); margin-top: 2px; }
.appt-info { flex: 1; }
.appt-name { font-size: 15px; font-weight: 700; color: var(--black); }
.appt-biz { font-size: 13px; color: var(--gray-text); margin-top: 2px; }
.appt-time { font-size: 12px; color: var(--gray-text); margin-top: 4px; }
.appt-status {
  font-size: 10px;
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 20px;
  flex-shrink: 0;
}
.appt-status.confirmed { background: rgba(124,58,237,0.1); color: var(--violet); }
.appt-status.completed { background: rgba(16,185,129,0.1); color: #059669; }
.appt-status.cancelled { background: rgba(239,68,68,0.1); color: #DC2626; }

/* ===================== BIZ REGISTRO ===================== */
#biz-register { background: var(--white); }
.biz-step-header {
  background: var(--black);
  padding: 50px 24px 28px;
}
.biz-step-header .back-btn { color: rgba(255,255,255,0.7); }
.biz-step-num {
  font-size: 13px;
  color: rgba(255,255,255,0.5);
  margin-top: 20px;
  font-weight: 600;
}
.biz-step-title { font-size: 22px; font-weight: 800; color: white; margin-top: 6px; }
.biz-step-sub { font-size: 13px; color: rgba(255,255,255,0.6); margin-top: 4px; }
.biz-steps-bar {
  display: flex; gap: 6px; margin-top: 20px;
}
.biz-step-bar {
  flex: 1; height: 3px; border-radius: 3px;
  background: rgba(255,255,255,0.2);
  transition: background 0.3s;
}
.biz-step-bar.done { background: var(--violet); }
.biz-step-bar.active { background: white; }
.biz-register-body { padding: 24px 20px 100px; }

/* Toggle */
.toggle-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid var(--gray-mid);
}
.toggle-item:last-child { border-bottom: none; }
.toggle-info .toggle-name { font-size: 15px; font-weight: 700; color: var(--black); }
.toggle-info .toggle-sub { font-size: 12px; color: var(--gray-text); margin-top: 3px; }
.toggle-switch {
  width: 46px; height: 26px;
  background: var(--gray-mid);
  border-radius: 13px;
  position: relative;
  cursor: pointer;
  transition: background 0.3s;
  flex-shrink: 0;
  border: none;
}
.toggle-switch.on { background: var(--gradient); }
.toggle-switch::after {
  content: '';
  position: absolute;
  width: 20px; height: 20px;
  background: white;
  border-radius: 50%;
  top: 3px; left: 3px;
  transition: left 0.3s;
  box-shadow: 0 1px 4px rgba(0,0,0,0.2);
}
.toggle-switch.on::after { left: 23px; }

/* ===================== HOME BUSINESS ===================== */
#home-biz {
  background: var(--gray-light);
  padding-bottom: 90px;
}
.biz-header {
  background: var(--black);
  padding: 50px 24px 28px;
  position: relative;
  overflow: hidden;
}
.biz-header::before {
  content: '';
  position: absolute;
  top: -60px; right: -40px;
  width: 200px; height: 200px;
  background: rgba(124,58,237,0.15);
  border-radius: 50%;
}
.biz-header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative; z-index: 1;
}
.biz-logo { font-size: 22px; font-weight: 800; color: white; letter-spacing: -0.5px; }
.biz-logo .biz-dot { color: var(--violet); }
.biz-greeting { font-size: 14px; color: rgba(255,255,255,0.6); margin-top: 18px; position: relative; z-index: 1; }
.biz-title { font-size: 22px; font-weight: 800; color: white; margin-top: 4px; position: relative; z-index: 1; }
.kpi-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 0;
  background: white;
  border-radius: var(--radius);
  overflow: hidden;
  margin: 20px;
  box-shadow: var(--shadow-sm);
}
.kpi-item {
  padding: 16px 8px;
  text-align: center;
  border-right: 1px solid var(--gray-mid);
}
.kpi-item:last-child { border-right: none; }
.kpi-value { font-size: 22px; font-weight: 800; color: var(--black); }
.kpi-label { font-size: 10px; color: var(--gray-text); font-weight: 600; margin-top: 3px; }
.kpi-icon { font-size: 14px; margin-bottom: 4px; }

/* ASISTENTE CARD */
.asistente-card {
  background: var(--black);
  border-radius: var(--radius-lg);
  padding: 20px;
  margin: 0 20px 16px;
  position: relative;
  overflow: hidden;
}
.asistente-card::before {
  content: '';
  position: absolute;
  top: -30px; right: -30px;
  width: 120px; height: 120px;
  background: rgba(124,58,237,0.3);
  border-radius: 50%;
}
.asistente-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
  position: relative; z-index: 1;
}
.asistente-avatar {
  width: 40px; height: 40px;
  border-radius: 50%;
  background: var(--gradient);
  display: flex; align-items: center; justify-content: center;
  font-size: 18px;
}
.asistente-title { font-size: 15px; font-weight: 800; color: white; }
.asistente-sub { font-size: 11px; color: rgba(255,255,255,0.5); }
.asistente-pulse {
  width: 8px; height: 8px;
  border-radius: 50%;
  background: #10B981;
  margin-left: auto;
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 0 rgba(16,185,129,0.5); }
  50% { box-shadow: 0 0 0 6px rgba(16,185,129,0); }
}
.asistente-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  position: relative; z-index: 1;
}
.asist-stat {
  background: rgba(255,255,255,0.06);
  border-radius: 12px;
  padding: 12px;
}
.asist-stat-num { font-size: 20px; font-weight: 800; color: white; }
.asist-stat-label { font-size: 11px; color: rgba(255,255,255,0.5); margin-top: 2px; }
.asist-stat.highlight { background: rgba(124,58,237,0.3); }
.asist-stat.highlight .asist-stat-num { color: #A78BFA; }

/* QUICK ACTIONS */
.quick-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  padding: 0 20px 16px;
}
.quick-action {
  background: white;
  border-radius: var(--radius);
  padding: 18px 16px;
  cursor: pointer;
  box-shadow: var(--shadow-sm);
  border: none;
  font-family: 'Plus Jakarta Sans', sans-serif;
  transition: transform 0.15s;
  text-align: left;
}
.quick-action:active { transform: scale(0.97); }
.quick-action .qa-icon { font-size: 26px; margin-bottom: 10px; }
.quick-action .qa-title { font-size: 14px; font-weight: 700; color: var(--black); }
.quick-action .qa-sub { font-size: 11px; color: var(--gray-text); margin-top: 3px; }

/* ===================== AGENDA ===================== */
#agenda {
  background: var(--gray-light);
  padding-bottom: 90px;
}
.agenda-header {
  background: var(--black);
  padding: 50px 24px 20px;
}
.agenda-title { font-size: 22px; font-weight: 800; color: white; }
.agenda-view-tabs {
  display: flex;
  gap: 6px;
  margin-top: 14px;
}
.view-tab {
  padding: 7px 18px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 700;
  color: rgba(255,255,255,0.6);
  background: rgba(255,255,255,0.08);
  border: none;
  cursor: pointer;
  font-family: 'Plus Jakarta Sans', sans-serif;
  transition: all 0.2s;
}
.view-tab.active { background: var(--gradient); color: white; }
.agenda-date-scroll {
  display: flex;
  gap: 10px;
  padding: 16px 20px;
  overflow-x: auto;
  scrollbar-width: none;
  background: white;
}
.agenda-date-scroll::-webkit-scrollbar { display: none; }
.date-pill {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  padding: 10px 14px;
  border-radius: var(--radius-sm);
  cursor: pointer;
  flex-shrink: 0;
  transition: all 0.15s;
  background: var(--gray-light);
}
.date-pill.active { background: var(--gradient); }
.date-pill .d-day { font-size: 10px; font-weight: 600; color: var(--gray-text); }
.date-pill .d-num { font-size: 18px; font-weight: 800; color: var(--black); }
.date-pill.active .d-day { color: rgba(255,255,255,0.8); }
.date-pill.active .d-num { color: white; }
.agenda-items { padding: 16px 20px; display: flex; flex-direction: column; gap: 10px; }
.agenda-item {
  background: white;
  border-radius: var(--radius);
  padding: 14px;
  display: flex;
  gap: 12px;
  align-items: center;
  box-shadow: var(--shadow-sm);
  position: relative;
  overflow: hidden;
}
.agenda-item::before {
  content: '';
  position: absolute;
  left: 0; top: 0; bottom: 0;
  width: 4px;
  border-radius: 4px 0 0 4px;
}
.agenda-item.confirmed::before { background: var(--violet); }
.agenda-item.pending::before { background: var(--blue); }
.agenda-item.cancelled::before { background: #9CA3AF; }
.agenda-time-col { text-align: center; min-width: 44px; }
.agenda-time { font-size: 13px; font-weight: 700; color: var(--black); }
.agenda-dur { font-size: 10px; color: var(--gray-text); }
.agenda-info { flex: 1; }
.agenda-client { font-size: 14px; font-weight: 700; color: var(--black); }
.agenda-service { font-size: 12px; color: var(--gray-text); margin-top: 2px; }
.agenda-badge {
  font-size: 10px;
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 20px;
}
.agenda-badge.confirmed { background: rgba(124,58,237,0.1); color: var(--violet); }
.agenda-badge.pending { background: rgba(37,99,235,0.1); color: var(--blue); }
.agenda-badge.cancelled { background: rgba(156,163,175,0.15); color: #6B7280; }

/* VISTA SEMANA */
.week-grid {
  background: white;
  overflow-x: auto;
  scrollbar-width: none;
}
.week-grid::-webkit-scrollbar { display: none; }
.week-header-row {
  display: grid;
  grid-template-columns: 44px repeat(7, 1fr);
  border-bottom: 1px solid var(--gray-mid);
  padding: 0 12px;
  background: white;
  position: sticky;
  top: 0;
  z-index: 2;
}
.week-day-col {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 10px 4px;
  gap: 4px;
}
.week-day-name { font-size: 9px; font-weight: 700; color: var(--gray-text); text-transform: uppercase; }
.week-day-num {
  width: 28px; height: 28px;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 13px; font-weight: 800;
  color: var(--black);
}
.week-day-num.today { background: var(--gradient); color: white; }
.week-body {
  display: grid;
  grid-template-columns: 44px repeat(7, 1fr);
  padding: 0 12px;
  position: relative;
}
.week-time-col {
  display: flex;
  flex-direction: column;
}
.week-hour-label {
  height: 52px;
  display: flex;
  align-items: flex-start;
  padding-top: 4px;
  font-size: 9px;
  color: var(--gray-text);
  font-weight: 600;
}
.week-day-events {
  position: relative;
  border-left: 1px solid var(--gray-mid);
}
.week-hour-line {
  height: 52px;
  border-bottom: 1px solid rgba(232,234,255,0.7);
}
.week-event {
  position: absolute;
  left: 2px; right: 2px;
  border-radius: 6px;
  padding: 3px 5px;
  font-size: 9px;
  font-weight: 700;
  overflow: hidden;
  cursor: pointer;
  z-index: 1;
  line-height: 1.3;
}
.week-event.confirmed { background: rgba(124,58,237,0.15); color: var(--violet); border-left: 2px solid var(--violet); }
.week-event.pending { background: rgba(37,99,235,0.12); color: var(--blue); border-left: 2px solid var(--blue); }
.week-event.cancelled { background: rgba(156,163,175,0.15); color: #6B7280; border-left: 2px solid #9CA3AF; }

/* VISTA MES */
.month-grid-wrap { padding: 16px 16px 0; }
.month-header-row {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  margin-bottom: 8px;
}
.month-day-name {
  text-align: center;
  font-size: 10px;
  font-weight: 700;
  color: var(--gray-text);
  padding: 4px 0;
}
.month-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 3px;
}
.month-cell {
  aspect-ratio: 1;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 4px 2px 3px;
  cursor: pointer;
  position: relative;
  transition: background 0.15s;
}
.month-cell:active { background: var(--gray-mid); }
.month-cell.other-month .month-cell-num { color: #D1D5DB; }
.month-cell.today { background: var(--gradient); }
.month-cell.today .month-cell-num { color: white; }
.month-cell.has-events .month-cell-num { color: var(--black); font-weight: 800; }
.month-cell-num { font-size: 12px; font-weight: 600; color: var(--black); line-height: 1; }
.month-dots { display: flex; gap: 2px; margin-top: 3px; flex-wrap: wrap; justify-content: center; }
.month-dot {
  width: 5px; height: 5px;
  border-radius: 50%;
}
.month-dot.confirmed { background: var(--violet); }
.month-dot.pending { background: var(--blue); }
.month-dot.cancelled { background: #9CA3AF; }
.month-legend {
  display: flex;
  gap: 16px;
  padding: 14px 16px;
  background: white;
  margin: 12px 16px 0;
  border-radius: var(--radius);
  box-shadow: var(--shadow-sm);
}
.legend-item { display: flex; align-items: center; gap: 6px; font-size: 11px; font-weight: 600; color: var(--gray-text); }
.legend-dot { width: 8px; height: 8px; border-radius: 50%; }

/* ===================== CLIENTES ===================== */
#clients {
  background: var(--gray-light);
  padding-bottom: 90px;
}
.clients-header {
  background: var(--black);
  padding: 50px 24px 20px;
}
.clients-title { font-size: 22px; font-weight: 800; color: white; }
.segment-chips {
  display: flex;
  gap: 8px;
  padding: 14px 20px;
  overflow-x: auto;
  scrollbar-width: none;
  background: white;
}
.segment-chips::-webkit-scrollbar { display: none; }
.chip {
  padding: 7px 16px;
  border-radius: 20px;
  font-size: 12px;
  font-weight: 700;
  color: var(--gray-text);
  background: var(--gray-light);
  border: none;
  cursor: pointer;
  font-family: 'Plus Jakarta Sans', sans-serif;
  flex-shrink: 0;
  transition: all 0.2s;
}
.chip.active { background: var(--gradient); color: white; }
.client-list { padding: 12px 20px; display: flex; flex-direction: column; gap: 10px; }
.client-card {
  background: white;
  border-radius: var(--radius);
  padding: 14px;
  display: flex;
  gap: 12px;
  align-items: center;
  box-shadow: var(--shadow-sm);
}
.client-avatar {
  width: 46px; height: 46px;
  border-radius: 50%;
  background: var(--gradient);
  display: flex; align-items: center; justify-content: center;
  font-size: 18px;
  font-weight: 700;
  color: white;
  flex-shrink: 0;
}
.client-name { font-size: 14px; font-weight: 700; color: var(--black); }
.client-meta { font-size: 12px; color: var(--gray-text); margin-top: 2px; }
.client-badge {
  font-size: 10px;
  font-weight: 700;
  padding: 4px 10px;
  border-radius: 20px;
  margin-left: auto;
}
.client-badge.vip { background: rgba(245,158,11,0.15); color: #B45309; }
.client-badge.frecuente { background: rgba(124,58,237,0.1); color: var(--violet); }
.client-badge.nuevo { background: rgba(16,185,129,0.1); color: #059669; }
.client-badge.inactivo { background: rgba(156,163,175,0.15); color: #6B7280; }

/* ===================== ASISTENTE ===================== */
#asistente {
  background: var(--black);
  padding-bottom: 90px;
  color: white;
}
.asist-header {
  background: var(--black);
  padding: 50px 24px 20px;
  border-bottom: 1px solid rgba(255,255,255,0.06);
}
.asist-title { font-size: 22px; font-weight: 800; color: white; }
.asist-sub-text { font-size: 13px; color: rgba(255,255,255,0.5); margin-top: 4px; }
.asist-section-title {
  font-size: 12px;
  font-weight: 700;
  color: rgba(255,255,255,0.4);
  letter-spacing: 1px;
  text-transform: uppercase;
  padding: 20px 24px 10px;
}
.asist-toggles { padding: 0 20px; }
.asist-toggle-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 0;
  border-bottom: 1px solid rgba(255,255,255,0.06);
}
.asist-toggle-item:last-child { border-bottom: none; }
.asist-toggle-left { display: flex; align-items: center; gap: 12px; }
.asist-toggle-icon {
  width: 38px; height: 38px;
  border-radius: 10px;
  background: rgba(124,58,237,0.2);
  display: flex; align-items: center; justify-content: center;
  font-size: 16px;
}
.asist-toggle-name { font-size: 14px; font-weight: 700; color: white; }
.asist-toggle-sub { font-size: 11px; color: rgba(255,255,255,0.4); margin-top: 2px; }

/* ACTIVITY LOG */
.activity-log { padding: 0 20px; display: flex; flex-direction: column; gap: 8px; }
.log-item {
  background: rgba(255,255,255,0.04);
  border-radius: 12px;
  padding: 12px 14px;
  display: flex;
  gap: 12px;
  align-items: center;
}
.log-icon { font-size: 16px; flex-shrink: 0; }
.log-text { flex: 1; font-size: 12px; color: rgba(255,255,255,0.7); line-height: 1.4; }
.log-text strong { color: white; }
.log-time { font-size: 10px; color: rgba(255,255,255,0.3); flex-shrink: 0; }
.log-status { font-size: 16px; }

/* ===================== REPORTES ===================== */
#reportes {
  background: var(--gray-light);
  padding-bottom: 90px;
}
.reportes-header {
  background: var(--black);
  padding: 50px 24px 20px;
}
.reportes-title { font-size: 22px; font-weight: 800; color: white; }
.period-chips {
  display: flex;
  gap: 8px;
  padding: 14px 20px;
  background: white;
}
.metric-cards { padding: 0 20px; display: flex; flex-direction: column; gap: 12px; margin-top: 4px; }
.metric-card {
  background: white;
  border-radius: var(--radius);
  padding: 18px;
  box-shadow: var(--shadow-sm);
}
.metric-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}
.metric-card-title { font-size: 13px; font-weight: 700; color: var(--gray-text); }
.metric-card-trend {
  font-size: 11px;
  font-weight: 700;
  padding: 3px 8px;
  border-radius: 20px;
}
.metric-card-trend.up { background: rgba(16,185,129,0.1); color: #059669; }
.metric-card-trend.down { background: rgba(239,68,68,0.1); color: #DC2626; }
.metric-big { font-size: 32px; font-weight: 800; color: var(--black); }
.metric-sub { font-size: 12px; color: var(--gray-text); margin-top: 4px; }
.bar-chart { display: flex; align-items: flex-end; gap: 8px; height: 80px; margin-top: 16px; }
.bar {
  flex: 1;
  background: var(--gradient-soft);
  border-radius: 6px 6px 0 0;
  position: relative;
  transition: height 0.5s ease;
}
.bar.highlight { background: var(--gradient); }
.bar-label { position: absolute; bottom: -18px; left: 50%; transform: translateX(-50%); font-size: 9px; color: var(--gray-text); white-space: nowrap; font-weight: 600; }
.services-list { display: flex; flex-direction: column; gap: 10px; margin-top: 8px; }
.service-rank {
  display: flex;
  align-items: center;
  gap: 10px;
}
.rank-num { font-size: 14px; font-weight: 800; color: var(--violet); width: 20px; }
.rank-bar-wrap { flex: 1; }
.rank-name { font-size: 13px; font-weight: 600; color: var(--black); }
.rank-bar-bg { height: 6px; background: var(--gray-mid); border-radius: 3px; margin-top: 4px; }
.rank-bar-fill { height: 100%; border-radius: 3px; background: var(--gradient); }
.rank-count { font-size: 12px; font-weight: 700; color: var(--gray-text); }

/* BOTTOM NAV BIZ */
.bottom-nav-biz {
  position: fixed;
  bottom: 0;
  width: 390px;
  background: var(--black);
  border-top: 1px solid rgba(255,255,255,0.06);
  display: flex;
  padding: 8px 0 20px;
  z-index: 100;
}
@media (max-width: 420px) { .bottom-nav-biz { width: 100vw; } }
.nav-item-biz {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  padding: 6px 0;
  background: none;
  border: none;
  font-family: 'Plus Jakarta Sans', sans-serif;
}
.nav-item-biz .nav-icon { display:flex; align-items:center; justify-content:center; color: rgba(255,255,255,0.3); width:22px; height:22px; }
.nav-item-biz .nav-label { color: rgba(255,255,255,0.3); font-size: 10px; font-weight: 600; }
.nav-item-biz.active .nav-icon { color: var(--violet); }
.nav-item-biz.active .nav-label { color: var(--violet); }
.nav-center-biz {
  width: 50px; height: 50px;
  background: var(--gradient);
  border-radius: 50%;
  margin-top: -20px;
  box-shadow: var(--shadow-md);
  display: flex; align-items: center; justify-content: center;
  font-size: 24px; color: white;
  border: none; cursor: pointer;
  transition: transform 0.15s;
}
.nav-center-biz:active { transform: scale(0.93); }

/* ===================== EXPLORAR ===================== */
#explore {
  background: var(--gray-light);
  padding-bottom: 90px;
}
.explore-header {
  background: var(--gradient);
  padding: 50px 24px 20px;
  position: relative;
  overflow: hidden;
}
.explore-header::before {
  content:'';position:absolute;top:-40px;right:-40px;
  width:160px;height:160px;background:rgba(255,255,255,0.07);border-radius:50%;
}
.explore-title { font-size: 22px; font-weight: 800; color: white; position:relative;z-index:1; }
.explore-sub { font-size: 13px; color: rgba(255,255,255,0.75); margin-top:3px; position:relative;z-index:1; }
.explore-search {
  display:flex;align-items:center;gap:10px;
  background:white;border-radius:var(--radius-sm);padding:13px 16px;
  margin-top:16px;position:relative;z-index:1;box-shadow:var(--shadow-sm);
}
.explore-search input { flex:1;border:none;outline:none;font-family:'Plus Jakarta Sans',sans-serif;font-size:14px;color:var(--black);background:transparent; }
.explore-search input::placeholder { color:#9CA3AF; }
.filter-row {
  display:flex;gap:8px;padding:14px 20px;
  overflow-x:auto;scrollbar-width:none;background:white;
}
.filter-row::-webkit-scrollbar { display:none; }
.filter-chip {
  padding:7px 16px;border-radius:20px;font-size:12px;font-weight:700;
  color:var(--gray-text);background:var(--gray-light);border:none;
  cursor:pointer;font-family:'Plus Jakarta Sans',sans-serif;flex-shrink:0;
  transition:all 0.2s;
}
.filter-chip.active { background:var(--gradient);color:white; }
.explore-grid {
  display:grid;grid-template-columns:1fr 1fr;
  gap:14px;padding:16px 20px;
}
.explore-card {
  background:white;border-radius:var(--radius);overflow:hidden;
  box-shadow:var(--shadow-sm);cursor:pointer;
  transition:transform 0.15s,box-shadow 0.15s;
}
.explore-card:active { transform:scale(0.97);box-shadow:none; }
.explore-card-img {
  height:90px;background:var(--gradient-soft);
  display:flex;align-items:center;justify-content:center;
  font-size:34px;position:relative;overflow:hidden;
}
.explore-card-img::after {
  content:'';position:absolute;inset:0;
  background:var(--gradient);opacity:0.1;
}
.explore-card-body { padding:10px 12px 12px; }
.explore-card-name { font-size:13px;font-weight:700;color:var(--black); }
.explore-card-cat { font-size:11px;color:var(--gray-text);margin-top:1px; }
.explore-card-footer { display:flex;justify-content:space-between;align-items:center;margin-top:8px; }
.explore-card-rating { display:flex;align-items:center;gap:3px;font-size:11px;font-weight:700;color:var(--black); }
.explore-card-price { font-size:11px;font-weight:700;color:var(--violet); }

/* ===================== LOGO SVG ===================== */
.logo-citado { font-weight: 800; letter-spacing: -0.5px; }
.logo-citado .cita { color: var(--black); }
.logo-citado .do { background: var(--gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
.logo-citado .dot-end { color: var(--violet); -webkit-text-fill-color: var(--violet); }

/* WHITE LOGO */
.logo-citado.white .cita { color: white; }
.logo-citado.white .do { background: rgba(255,255,255,0.8); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
.logo-citado.white .dot-end { color: rgba(255,255,255,0.7); -webkit-text-fill-color: rgba(255,255,255,0.7); }

/* HORIZONTAL PROGRESS */
.h-progress {
  height: 4px;
  background: var(--gray-mid);
  border-radius: 2px;
  margin-bottom: 24px;
}
.h-progress-fill {
  height: 100%;
  background: var(--gradient);
  border-radius: 2px;
  transition: width 0.4s ease;
}

/* UTILITIES */
.mt-4 { margin-top: 4px; }
.mt-8 { margin-top: 8px; }
.mt-12 { margin-top: 12px; }
.mt-16 { margin-top: 16px; }
.mt-20 { margin-top: 20px; }
.mt-24 { margin-top: 24px; }
.section-pad { padding: 0 20px; }
.text-xs { font-size: 11px; color: var(--gray-text); }

/* RIPPLE effect */
.ripple {
  position: relative;
  overflow: hidden;
}
.ripple::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(124,58,237,0.1);
  border-radius: inherit;
  opacity: 0;
  transition: opacity 0.3s;
}
.ripple:active::after { opacity: 1; }
</style>
</head>
<body>
<div class="phone">

<!-- ===== SPLASH ===== -->
<div class="screen active" id="splash">
  <div class="splash-logo">
    <div class="logo-text">Cita<span class="logo-do">Do.</span></div>
  </div>
  <div class="splash-tagline">RESERVA · CONECTA · ORGANIZA</div>
  <div class="splash-dots">
    <span></span><span></span><span></span>
  </div>
</div>

<!-- ===== BIENVENIDA ===== -->
<div class="screen" id="welcome">
  <div class="welcome-hero">
    <div class="welcome-logo">CitaDo<span class="dot">.</span></div>
    <div class="welcome-tagline">RESERVA · CONECTA · ORGANIZA</div>
    <div class="welcome-title">El marketplace de<br><span>servicios de RD.</span></div>
  </div>
  <div class="welcome-body">
    <p>CitaDo <strong>conecta personas</strong> con profesionales y les da el poder de <strong>gestionar su negocio</strong> en un solo lugar.</p>
    <button class="btn-primary" onclick="goTo('login')">
      <span style="display:flex;"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span> Reservar Servicios
    </button>
    <button class="btn-secondary" onclick="goTo('login-biz')">
      <span style="display:flex;"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 21H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="4" y="3" width="16" height="18" rx="1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 21V13H15V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="9" y="7" width="2" height="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="13" y="7" width="2" height="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span> Administrar mi Negocio
    </button>
    <p class="text-xs" style="text-align:center;margin-top:20px;">Al continuar aceptas los <strong style="color:var(--violet)">Términos de uso</strong> y la <strong style="color:var(--violet)">Política de privacidad</strong></p>
  </div>
</div>

<!-- ===== LOGIN CLIENTE ===== -->
<div class="screen" id="login">
  <div class="login-header">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="login-title">Bienvenido de vuelta</div>
    <div class="login-sub">Inicia sesión o crea tu cuenta</div>
  </div>
  <div class="login-body">
    <div class="form-group">
      <label class="form-label">Tu nombre</label>
      <input class="form-input" type="text" placeholder="ej. Vanessa" id="client-name-input" value="Vanessa">
    </div>
    <div class="form-group">
      <label class="form-label">Correo electrónico</label>
      <input class="form-input" type="email" placeholder="tu@correo.com">
    </div>
    <div class="form-group">
      <label class="form-label">Contraseña</label>
      <input class="form-input" type="password" placeholder="••••••••">
    </div>
    <button class="btn-primary" onclick="enterClientApp()">Entrar →</button>
    <div class="divider"><hr><span>o continuar con</span><hr></div>
    <button class="btn-google">
      <svg class="google-icon" viewBox="0 0 24 24"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>
      Continuar con Google
    </button>
  </div>
</div>

<!-- ===== LOGIN BIZ ===== -->
<div class="screen" id="login-biz">
  <div class="login-header" style="background: var(--black);">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="login-title">Bienvenido, negocio</div>
    <div class="login-sub">Gestiona todo desde CitaDo Business</div>
  </div>
  <div class="login-body">
    <div class="form-group">
      <label class="form-label">Correo electrónico</label>
      <input class="form-input" type="email" placeholder="negocio@correo.com">
    </div>
    <div class="form-group">
      <label class="form-label">Contraseña</label>
      <input class="form-input" type="password" placeholder="••••••••">
    </div>
    <button class="btn-primary" onclick="goTo('biz-register')">Entrar como Negocio →</button>
    <div class="divider"><hr><span>¿primera vez?</span><hr></div>
    <button class="btn-secondary" onclick="goTo('biz-register')">Crear cuenta nueva</button>
  </div>
</div>

<!-- ===== HOME CLIENTE ===== -->
<div class="screen" id="home-client">
  <div class="home-header">
    <div style="display:flex;justify-content:space-between;align-items:center;position:relative;z-index:1;">
      <div class="header-logo">CitaDo<span class="dot">.</span></div>
      <div class="header-actions">
        <button class="header-btn"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18 9C18 5.68629 15.3137 3 12 3C8.68629 3 6 5.68629 6 9C6 13.5 4 15 4 15H20C20 15 18 13.5 18 9Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.73 21C13.5542 21.3031 13.3019 21.5547 12.9982 21.7295C12.6946 21.9044 12.3504 21.9965 12 21.9965C11.6496 21.9965 11.3054 21.9044 11.0018 21.7295C10.6982 21.5547 10.4458 21.3031 10.27 21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <button class="header-btn"></button>
      </div>
    </div>
    <div class="home-greeting">¡Hola, <span id="client-name">Vanessa</span>! </div>
    <div class="home-question">¿Qué necesitas<br><em>agendar hoy?</em></div>
    <div class="search-bar">
      <span class="search-icon" style="color:var(--violet);display:flex;"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 20L16.65 16.65" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      <input type="text" placeholder="Buscar servicios, negocios...">
    </div>
  </div>

  <!-- Categorías -->
  <div class="section-header">
    <span class="section-title">Categorías</span>
    <span class="section-link">Ver todas</span>
  </div>
  <div class="categories-scroll">
    <div class="cat-item active" onclick="goTo('biz-profile')">
      <div class="cat-icon-wrap"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <span class="cat-name">Barbería</span>
    </div>
    <div class="cat-item" onclick="goTo('biz-profile')">
      <div class="cat-icon-wrap"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 3L13.5 8.5H19L14.5 12L16 17.5L12 14L8 17.5L9.5 12L5 8.5H10.5L12 3Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <span class="cat-name">Belleza</span>
    </div>
    <div class="cat-item" onclick="goTo('biz-profile')">
      <div class="cat-icon-wrap"><svg width="26" height="26" viewBox="0 0 24 24" fill="none"><path d="M12 3C9 3 6.5 5.5 6.5 8.5C6.5 10 7 11.3 7.9 12.3C7.3 12.8 7 13.6 7 14.5C7 16.4 8.6 18 10.5 18H13.5C15.4 18 17 16.4 17 14.5C17 13.6 16.7 12.8 16.1 12.3C17 11.3 17.5 10 17.5 8.5C17.5 5.5 15 3 12 3Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 21H15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M10.5 18V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M13.5 18V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg></div>
      <span class="cat-name">Psicología</span>
    </div>
    <div class="cat-item" onclick="goTo('biz-profile')">
      <div class="cat-icon-wrap"><svg width="26" height="26" viewBox="0 0 24 24" fill="none"><path d="M21 3C21 3 15 5 12 9C9 13 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M21 3C21 3 20 10 16 14C12 18 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 18C9 18 7 15 4 21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <span class="cat-name">Spa</span>
    </div>
    <div class="cat-item" onclick="goTo('biz-profile')">
      <div class="cat-icon-wrap"><svg width="26" height="26" viewBox="0 0 24 24" fill="none"><path d="M12 7C9 7 6 9.5 6 13C6 16.5 8.5 19 12 19C15.5 19 18 16.5 18 13C18 9.5 15 7 12 7Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M12 4C12 4 13.5 2.5 15 3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <span class="cat-name">Nutrición</span>
    </div>
    <div class="cat-item" onclick="goTo('biz-profile')">
      <div class="cat-icon-wrap"><svg width="26" height="26" viewBox="0 0 24 24" fill="none"><path d="M6.5 17C5 15.5 4 13.5 4 11.5C4 8 6.5 5 10 4.5L11 8L14 6L15.5 10L19 9.5C19.5 13 18 16 15.5 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M6.5 17C8 19 10 20 12 20C14 20 15.5 17.5 15.5 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <span class="cat-name">Fitness</span>
    </div>
    <div class="cat-item" onclick="goTo('biz-profile')">
      <div class="cat-icon-wrap"><svg width="26" height="26" viewBox="0 0 24 24" fill="none"><circle cx="7" cy="9" r="2" stroke="currentColor" stroke-width="1.5"/><circle cx="17" cy="9" r="2" stroke="currentColor" stroke-width="1.5"/><circle cx="5" cy="15" r="1.5" stroke="currentColor" stroke-width="1.5"/><circle cx="19" cy="15" r="1.5" stroke="currentColor" stroke-width="1.5"/><path d="M12 13C9.5 13 7.5 15 8 17.5C8.5 19.5 10 21 12 21C14 21 15.5 19.5 16 17.5C16.5 15 14.5 13 12 13Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <span class="cat-name">Mascotas</span>
    </div>
  </div>

  <!-- Destacados -->
  <div class="section-header" style="margin-top:12px;">
    <span class="section-title">Destacados</span>
    <span class="section-link">Ver más</span>
  </div>
  <div class="cards-scroll">
    <div class="biz-card" onclick="goTo('biz-profile')">
      <div class="biz-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="biz-card-body">
        <div class="biz-card-name">Barbería Urbana</div>
        <div class="biz-card-cat">Barbería · Piantini</div>
        <div class="biz-card-footer">
          <div class="rating"><span class="star">⭐</span> 4.9</div>
          <div class="biz-card-dist">0.8 km</div>
        </div>
      </div>
    </div>
    <div class="biz-card" onclick="goTo('biz-profile')">
      <div class="biz-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 3L13.5 8.5H19L14.5 12L16 17.5L12 14L8 17.5L9.5 12L5 8.5H10.5L12 3Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="biz-card-body">
        <div class="biz-card-name">Studio Glow</div>
        <div class="biz-card-cat">Uñas & Belleza · Naco</div>
        <div class="biz-card-footer">
          <div class="rating"><span class="star">⭐</span> 4.8</div>
          <div class="biz-card-dist">1.2 km</div>
        </div>
      </div>
    </div>
    <div class="biz-card" onclick="goTo('biz-profile')">
      <div class="biz-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none"><path d="M21 3C21 3 15 5 12 9C9 13 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M21 3C21 3 20 10 16 14C12 18 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 18C9 18 7 15 4 21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="biz-card-body">
        <div class="biz-card-name">Serenity Spa</div>
        <div class="biz-card-cat">Spa & Bienestar · Evaristo</div>
        <div class="biz-card-footer">
          <div class="rating"><span class="star">⭐</span> 5.0</div>
          <div class="biz-card-dist">1.9 km</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Mejor valorados -->
  <div class="section-header" style="margin-top:12px;">
    <span class="section-title">Mejor valorados</span>
    <span class="section-link">Ver más</span>
  </div>
  <div class="list-cards">
    <div class="list-card" onclick="goTo('biz-profile')">
      <div class="list-card-icon" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><path d="M12 3C9 3 6.5 5.5 6.5 8.5C6.5 10 7 11.3 7.9 12.3C7.3 12.8 7 13.6 7 14.5C7 16.4 8.6 18 10.5 18H13.5C15.4 18 17 16.4 17 14.5C17 13.6 16.7 12.8 16.1 12.3C17 11.3 17.5 10 17.5 8.5C17.5 5.5 15 3 12 3Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 21H15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M10.5 18V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M13.5 18V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg></div>
      <div class="list-card-info">
        <div class="list-card-name">Dra. Ana García</div>
        <div class="list-card-sub">Psicóloga · Bella Vista</div>
        <div class="list-card-meta">
          <div class="rating"><span class="star">⭐</span> 5.0</div>
          <span class="tag">Disponible</span>
        </div>
      </div>
    </div>
    <div class="list-card" onclick="goTo('biz-profile')">
      <div class="list-card-icon" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><path d="M6.5 17C5 15.5 4 13.5 4 11.5C4 8 6.5 5 10 4.5L11 8L14 6L15.5 10L19 9.5C19.5 13 18 16 15.5 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M6.5 17C8 19 10 20 12 20C14 20 15.5 17.5 15.5 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="list-card-info">
        <div class="list-card-name">FitLife Training</div>
        <div class="list-card-sub">Personal Training · Serralles</div>
        <div class="list-card-meta">
          <div class="rating"><span class="star">⭐</span> 4.9</div>
          <span class="tag">+50 reseñas</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Bottom Nav Cliente -->
  <div class="bottom-nav">
    <button class="nav-item active" onclick="showClientTab(this,'home-client')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      <span class="nav-label">Inicio</span>
    </button>
    <button class="nav-item" onclick="showClientTab(this,'explore')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 20L16.65 16.65" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      <span class="nav-label">Explorar</span>
    </button>
    <button class="nav-center-btn"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item" onclick="showClientTab(this,'my-appointments')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span>
      <span class="nav-label">Mis citas</span>
    </button>
    <button class="nav-item">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="8" r="4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 20C4 17.7909 7.58172 16 12 16C16.4183 16 20 17.7909 20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      <span class="nav-label">Perfil</span>
    </button>
  </div>
</div>

<!-- ===== EXPLORAR ===== -->
<div class="screen" id="explore">
  <div class="explore-header">
    <div class="explore-title">Explorar servicios</div>
    <div class="explore-sub">+200 negocios en Santo Domingo</div>
    <div class="explore-search">
      <span style="color:var(--violet);display:flex;"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 20L16.65 16.65" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      <input type="text" placeholder="Buscar negocio o servicio...">
    </div>
  </div>

  <!-- Filtros -->
  <div class="filter-row">
    <button class="filter-chip active" onclick="filterExplore(this,'todos')">Todos</button>
    <button class="filter-chip" onclick="filterExplore(this,'barberia')">Barbería</button>
    <button class="filter-chip" onclick="filterExplore(this,'belleza')">Belleza</button>
    <button class="filter-chip" onclick="filterExplore(this,'psicologia')">Psicología</button>
    <button class="filter-chip" onclick="filterExplore(this,'spa')">Spa</button>
    <button class="filter-chip" onclick="filterExplore(this,'fitness')">Fitness</button>
    <button class="filter-chip" onclick="filterExplore(this,'nutricion')">Nutrición</button>
  </div>

  <!-- Ordenar -->
  <div style="padding:10px 20px 0;display:flex;justify-content:space-between;align-items:center;">
    <span style="font-size:12px;font-weight:700;color:var(--gray-text);">58 resultados</span>
    <button style="font-size:12px;font-weight:700;color:var(--violet);background:none;border:none;cursor:pointer;">Ordenar ↓</button>
  </div>

  <!-- Grid de negocios -->
  <div class="explore-grid">
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">Barbería Urbana</div>
        <div class="explore-card-cat">Barbería · Piantini</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 4.9 (127)</div>
          <div class="explore-card-price">Desde RD$350</div>
        </div>
      </div>
    </div>
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 3L13.5 8.5H19L14.5 12L16 17.5L12 14L8 17.5L9.5 12L5 8.5H10.5L12 3Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">Studio Glow</div>
        <div class="explore-card-cat">Uñas · Naco</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 4.8 (89)</div>
          <div class="explore-card-price">Desde RD$600</div>
        </div>
      </div>
    </div>
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none"><path d="M21 3C21 3 15 5 12 9C9 13 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M21 3C21 3 20 10 16 14C12 18 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 18C9 18 7 15 4 21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">Serenity Spa</div>
        <div class="explore-card-cat">Spa · Evaristo M.</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 5.0 (64)</div>
          <div class="explore-card-price">Desde RD$1,200</div>
        </div>
      </div>
    </div>
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none"><path d="M12 3C9 3 6.5 5.5 6.5 8.5C6.5 10 7 11.3 7.9 12.3C7.3 12.8 7 13.6 7 14.5C7 16.4 8.6 18 10.5 18H13.5C15.4 18 17 16.4 17 14.5C17 13.6 16.7 12.8 16.1 12.3C17 11.3 17.5 10 17.5 8.5C17.5 5.5 15 3 12 3Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 21H15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M10.5 18V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M13.5 18V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">Dra. Ana García</div>
        <div class="explore-card-cat">Psicóloga · Bella Vista</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 5.0 (42)</div>
          <div class="explore-card-price">Desde RD$1,800</div>
        </div>
      </div>
    </div>
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none"><path d="M6.5 17C5 15.5 4 13.5 4 11.5C4 8 6.5 5 10 4.5L11 8L14 6L15.5 10L19 9.5C19.5 13 18 16 15.5 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M6.5 17C8 19 10 20 12 20C14 20 15.5 17.5 15.5 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">FitLife Training</div>
        <div class="explore-card-cat">Fitness · Serralles</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 4.9 (78)</div>
          <div class="explore-card-price">Desde RD$800</div>
        </div>
      </div>
    </div>
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none"><path d="M12 7C9 7 6 9.5 6 13C6 16.5 8.5 19 12 19C15.5 19 18 16.5 18 13C18 9.5 15 7 12 7Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M12 4C12 4 13.5 2.5 15 3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">Nutrición 360</div>
        <div class="explore-card-cat">Nutrición · Gazcue</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 4.7 (33)</div>
          <div class="explore-card-price">Desde RD$1,500</div>
        </div>
      </div>
    </div>
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">Classic Cuts</div>
        <div class="explore-card-cat">Barbería · Los Prados</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 4.6 (55)</div>
          <div class="explore-card-price">Desde RD$300</div>
        </div>
      </div>
    </div>
    <div class="explore-card" onclick="goTo('biz-profile')">
      <div class="explore-card-img" style="color:var(--violet);"><svg width="36" height="36" viewBox="0 0 24 24" fill="none"><path d="M21 3C21 3 15 5 12 9C9 13 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M21 3C21 3 20 10 16 14C12 18 9 18 9 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 18C9 18 7 15 4 21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="explore-card-body">
        <div class="explore-card-name">Zen Wellness</div>
        <div class="explore-card-cat">Spa · La Esperilla</div>
        <div class="explore-card-footer">
          <div class="explore-card-rating">⭐ 4.8 (47)</div>
          <div class="explore-card-price">Desde RD$900</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Bottom Nav -->
  <div class="bottom-nav">
    <button class="nav-item" onclick="showClientTab(this,'home-client')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Inicio</span>
    </button>
    <button class="nav-item active">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 20L16.65 16.65" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Explorar</span>
    </button>
    <button class="nav-center-btn"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item" onclick="showClientTab(this,'my-appointments')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span><span class="nav-label">Mis citas</span>
    </button>
    <button class="nav-item">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="8" r="4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 20C4 17.7909 7.58172 16 12 16C16.4183 16 20 17.7909 20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Perfil</span>
    </button>
  </div>
</div>

<!-- ===== PERFIL NEGOCIO ===== -->
<div class="screen" id="biz-profile">
  <div class="profile-header">
    <div class="profile-cover" style="color:rgba(255,255,255,0.6);">
      <svg width="60" height="60" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
      <button class="profile-back" onclick="goBack()">←</button>
    </div>
    <div class="profile-info">
      <div class="profile-row">
        <div>
          <div class="profile-name">Barbería Urbana</div>
          <div class="profile-cat">Barbería · Piantini, Santo Domingo</div>
        </div>
        <div class="profile-rating-big">
          <span class="stars">⭐</span>
          <span class="score">4.9</span>
          <span class="count">(127)</span>
        </div>
      </div>
      <div class="profile-tags">
        <span class="profile-tag"><span style="display:inline-flex;align-items:center;gap:3px;"><svg width="12" height="12" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2C8.68629 2 6 4.68629 6 8C6 12.4183 12 22 12 22C12 22 18 12.4183 18 8C18 4.68629 15.3137 2 12 2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="8" r="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> 0.8 km</span></span>
        <span class="profile-tag"><span style="display:inline-flex;align-items:center;gap:3px;"><svg width="12" height="12" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V12L15 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Abre 9:00 AM</span></span>
        <span class="profile-tag"><span style="display:inline-flex;align-items:center;gap:3px;"><svg width="12" height="12" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 6L9 17L4 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Disponible hoy</span></span>
      </div>
      <div class="profile-tabs">
        <button class="tab-btn active" onclick="switchTab(this,'tab-services')">Servicios</button>
        <button class="tab-btn" onclick="switchTab(this,'tab-reviews')">Reseñas</button>
        <button class="tab-btn" onclick="switchTab(this,'tab-info')">Info</button>
      </div>
    </div>
  </div>

  <div id="tab-services" class="tab-content active">
    <div class="service-item" onclick="goTo('booking-1')">
      <div><div class="service-name">Corte de Cabello</div><div class="service-duration">⏱ 30 min</div></div>
      <div class="service-price">RD$350</div>
    </div>
    <div class="service-item" onclick="goTo('booking-1')">
      <div><div class="service-name">Corte + Barba</div><div class="service-duration">⏱ 45 min</div></div>
      <div class="service-price">RD$550</div>
    </div>
    <div class="service-item" onclick="goTo('booking-1')">
      <div><div class="service-name">Afeitado Clásico</div><div class="service-duration">⏱ 30 min</div></div>
      <div class="service-price">RD$400</div>
    </div>
    <div class="service-item" onclick="goTo('booking-1')">
      <div><div class="service-name">Diseño de Barba</div><div class="service-duration">⏱ 20 min</div></div>
      <div class="service-price">RD$250</div>
    </div>
    <div class="service-item" onclick="goTo('booking-1')">
      <div><div class="service-name">Tratamiento Capilar</div><div class="service-duration">⏱ 60 min</div></div>
      <div class="service-price">RD$800</div>
    </div>
  </div>
  <div id="tab-reviews" class="tab-content">
    <div style="padding: 8px 0;">
      <div class="list-card" style="margin-bottom:10px;">
        <div class="list-card-icon" style="background:rgba(245,158,11,0.1);"></div>
        <div class="list-card-info">
          <div class="list-card-name">Carlos M.</div>
          <div class="list-card-sub">⭐⭐⭐⭐⭐ · Hace 2 días</div>
          <div style="font-size:13px;color:#374151;margin-top:6px;">"Excelente servicio, muy profesional. Definitivamente vuelvo."</div>
        </div>
      </div>
      <div class="list-card">
        <div class="list-card-icon" style="background:rgba(16,185,129,0.1);"></div>
        <div class="list-card-info">
          <div class="list-card-name">Pedro R.</div>
          <div class="list-card-sub">⭐⭐⭐⭐⭐ · Hace 1 semana</div>
          <div style="font-size:13px;color:#374151;margin-top:6px;">"El mejor corte que me he dado en Santo Domingo."</div>
        </div>
      </div>
    </div>
  </div>
  <div id="tab-info" class="tab-content">
    <div class="confirm-card">
      <div class="confirm-row"><span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2C8.68629 2 6 4.68629 6 8C6 12.4183 12 22 12 22C12 22 18 12.4183 18 8C18 4.68629 15.3137 2 12 2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="8" r="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Dirección</span><span class="confirm-value" style="font-size:12px;">Av. Abraham Lincoln, Piantini</span></div>
      <div class="confirm-row"><span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M22 16.92V19.92C22 20.4704 21.5523 20.9204 21 20.9204C9.95431 20.9204 1 11.9661 1 0.920373C1 0.370089 1.44772 -0.0799073 2 -0.0799073H5C5.55228 -0.0799073 6 0.370089 6 0.920373C6 2.42037 6.25 3.87037 6.71 5.23037C6.85 5.64037 6.74 6.10037 6.41 6.41037L4.09 8.73037C5.57 11.9004 8.1 14.4304 11.27 15.9104L13.59 13.5904C13.9 13.2704 14.36 13.1504 14.77 13.3004C16.13 13.7504 17.58 14.0004 19.08 14.0004C19.6323 14.0004 20.08 14.4481 20.08 15.0004L22 16.92Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Teléfono</span><span class="confirm-value">849-555-0123</span></div>
      <div class="confirm-row"><span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V12L15 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Horario</span><span class="confirm-value" style="font-size:12px;">Lun–Sáb 9AM–8PM</span></div>
      <div class="confirm-row"><span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="2" y="5" width="20" height="14" rx="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 10H22" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Pagos</span><span class="confirm-value" style="font-size:12px;">Efectivo, tarjeta, transferencia</span></div>
    </div>
  </div>

  <div class="profile-cta">
    <button class="btn-primary" onclick="goTo('booking-1')"><svg width="14" height="14" viewBox="0 0 24 24" fill="none"><circle cx="12" cy="8" r="4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 20C4 17.7909 7.58172 16 12 16C16.4183 16 20 17.7909 20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>️ Reservar ahora</button>
  </div>
</div>

<!-- ===== BOOKING 1: SERVICIO ===== -->
<div class="screen" id="booking-1">
  <div class="booking-header">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="booking-steps">
      <div class="step-dot active">1</div>
      <div class="step-line"></div>
      <div class="step-dot">2</div>
      <div class="step-line"></div>
      <div class="step-dot">3</div>
      <div class="step-line"></div>
      <div class="step-dot">4</div>
      <div class="step-line"></div>
      <div class="step-dot">5</div>
    </div>
    <div class="booking-title">Elige tu servicio</div>
    <div class="booking-sub">Barbería Urbana · Piantini</div>
  </div>
  <div class="booking-body">
    <div class="option-grid">
      <div class="option-card selected" onclick="selectOption(this)">
        <div class="option-icon">✂️</div>
        <div class="option-name">Corte de Cabello</div>
        <div class="option-sub">30 min</div>
        <div class="option-price">RD$350</div>
      </div>
      <div class="option-card" onclick="selectOption(this)">
        <div class="option-icon" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div class="option-name">Corte + Barba</div>
        <div class="option-sub">45 min</div>
        <div class="option-price">RD$550</div>
      </div>
      <div class="option-card" onclick="selectOption(this)">
        <div class="option-icon" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div class="option-name">Afeitado Clásico</div>
        <div class="option-sub">30 min</div>
        <div class="option-price">RD$400</div>
      </div>
      <div class="option-card" onclick="selectOption(this)">
        <div class="option-icon" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div class="option-name">Tratamiento Capilar</div>
        <div class="option-sub">60 min</div>
        <div class="option-price">RD$800</div>
      </div>
    </div>
    <button class="btn-primary" style="margin-top:28px;" onclick="goTo('booking-2')">Continuar →</button>
  </div>
</div>

<!-- ===== BOOKING 2: PROFESIONAL ===== -->
<div class="screen" id="booking-2">
  <div class="booking-header">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="booking-steps">
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot active">2</div>
      <div class="step-line"></div>
      <div class="step-dot">3</div>
      <div class="step-line"></div>
      <div class="step-dot">4</div>
      <div class="step-line"></div>
      <div class="step-dot">5</div>
    </div>
    <div class="booking-title">Elige tu barbero</div>
    <div class="booking-sub">¿Con quién prefieres tu cita?</div>
  </div>
  <div class="booking-body">
    <div class="prof-option selected" onclick="selectProf(this)">
      <div class="prof-avatar">✂️</div>
      <div class="prof-info">
        <div class="prof-name">Miguel Ángel Reyes</div>
        <div class="prof-role">Barbero Senior · 5 años exp.</div>
        <div class="prof-rating"><span class="star">⭐</span> 4.9 · 89 reseñas</div>
      </div>
    </div>
    <div class="prof-option" onclick="selectProf(this)">
      <div class="prof-avatar" style="background:linear-gradient(135deg,#10B981,#059669);" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="prof-info">
        <div class="prof-name">José Manuel Torres</div>
        <div class="prof-role">Barbero · 3 años exp.</div>
        <div class="prof-rating"><span class="star">⭐</span> 4.8 · 54 reseñas</div>
      </div>
    </div>
    <div class="prof-option" onclick="selectProf(this)">
      <div class="prof-avatar" style="background:linear-gradient(135deg,#F59E0B,#D97706);" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="prof-info">
        <div class="prof-name">Cualquier disponible</div>
        <div class="prof-role">El primero disponible</div>
        <div class="prof-rating">Tiempo de espera menor</div>
      </div>
    </div>
    <button class="btn-primary" style="margin-top:24px;" onclick="goTo('booking-3')">Continuar →</button>
  </div>
</div>

<!-- ===== BOOKING 3: FECHA ===== -->
<div class="screen" id="booking-3">
  <div class="booking-header">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="booking-steps">
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot active">3</div>
      <div class="step-line"></div>
      <div class="step-dot">4</div>
      <div class="step-line"></div>
      <div class="step-dot">5</div>
    </div>
    <div class="booking-title">Selecciona la fecha</div>
    <div class="booking-sub">Junio 2026</div>
  </div>
  <div class="booking-body">
    <div class="calendar">
      <div class="cal-header">
        <span class="cal-month">Junio 2026</span>
        <div style="display:flex;gap:4px;">
          <button class="cal-nav">‹</button>
          <button class="cal-nav">›</button>
        </div>
      </div>
      <div class="cal-days-header">
        <div class="cal-day-name">D</div>
        <div class="cal-day-name">L</div>
        <div class="cal-day-name">M</div>
        <div class="cal-day-name">M</div>
        <div class="cal-day-name">J</div>
        <div class="cal-day-name">V</div>
        <div class="cal-day-name">S</div>
      </div>
      <div class="cal-days" id="cal-days">
        <!-- Filled by JS -->
      </div>
    </div>
    <button class="btn-primary" style="margin-top:24px;" id="btn-cal-continue" onclick="goTo('booking-4')" disabled style="opacity:0.5;">Continuar →</button>
  </div>
</div>

<!-- ===== BOOKING 4: HORA ===== -->
<div class="screen" id="booking-4">
  <div class="booking-header">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="booking-steps">
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot active">4</div>
      <div class="step-line"></div>
      <div class="step-dot">5</div>
    </div>
    <div class="booking-title">Selecciona la hora</div>
    <div class="booking-sub">Jueves, 19 junio · Miguel Ángel</div>
  </div>
  <div class="booking-body">
    <div style="font-size:13px;font-weight:700;color:var(--gray-text);margin-bottom:14px;">MAÑANA</div>
    <div class="time-grid">
      <div class="time-slot" onclick="selectTime(this)">9:00 AM</div>
      <div class="time-slot" onclick="selectTime(this)">9:30 AM</div>
      <div class="time-slot unavailable">10:00 AM</div>
      <div class="time-slot" onclick="selectTime(this)">10:30 AM</div>
      <div class="time-slot unavailable">11:00 AM</div>
      <div class="time-slot selected" onclick="selectTime(this)">11:30 AM</div>
    </div>
    <div style="font-size:13px;font-weight:700;color:var(--gray-text);margin:20px 0 14px;">TARDE</div>
    <div class="time-grid">
      <div class="time-slot" onclick="selectTime(this)">2:00 PM</div>
      <div class="time-slot" onclick="selectTime(this)">2:30 PM</div>
      <div class="time-slot" onclick="selectTime(this)">3:00 PM</div>
      <div class="time-slot unavailable">3:30 PM</div>
      <div class="time-slot" onclick="selectTime(this)">4:00 PM</div>
      <div class="time-slot" onclick="selectTime(this)">4:30 PM</div>
    </div>
    <button class="btn-primary" style="margin-top:28px;" onclick="goTo('booking-5')">Continuar →</button>
  </div>
</div>

<!-- ===== BOOKING 5: CONFIRMAR ===== -->
<div class="screen" id="booking-5">
  <div class="booking-header">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="booking-steps">
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot done">✓</div>
      <div class="step-line done"></div>
      <div class="step-dot active">5</div>
    </div>
    <div class="booking-title">Confirmar reserva</div>
    <div class="booking-sub">Revisa los detalles antes de confirmar</div>
  </div>
  <div class="booking-body">
    <div class="confirm-card">
      <div class="confirm-row">
        <span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 21H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="4" y="3" width="16" height="18" rx="1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 21V13H15V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="9" y="7" width="2" height="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="13" y="7" width="2" height="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Negocio</span>
        <span class="confirm-value">Barbería Urbana</span>
      </div>
      <div class="confirm-row">
        <span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Servicio</span>
        <span class="confirm-value">Corte de Cabello</span>
      </div>
      <div class="confirm-row">
        <span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="8" r="4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 20C4 17.7909 7.58172 16 12 16C16.4183 16 20 17.7909 20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Barbero</span>
        <span class="confirm-value">Miguel Ángel Reyes</span>
      </div>
      <div class="confirm-row">
        <span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg> Fecha</span>
        <span class="confirm-value">Jueves, 19 Jun 2026</span>
      </div>
      <div class="confirm-row">
        <span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V12L15 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Hora</span>
        <span class="confirm-value">11:30 AM</span>
      </div>
      <div class="confirm-row">
        <span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V12L15 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Duración</span>
        <span class="confirm-value">30 minutos</span>
      </div>
      <div class="confirm-row">
        <span class="confirm-label" style="display:flex;align-items:center;gap:5px;color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="2" y="5" width="20" height="14" rx="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 10H22" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg> Total</span>
        <span class="confirm-value price">RD$350</span>
      </div>
    </div>
    <div style="background:rgba(124,58,237,0.08);border-radius:var(--radius-sm);padding:14px;margin-bottom:20px;display:flex;gap:10px;align-items:flex-start;">
      <span style="color:var(--violet);display:flex;"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18 9C18 5.68629 15.3137 3 12 3C8.68629 3 6 5.68629 6 9C6 13.5 4 15 4 15H20C20 15 18 13.5 18 9Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.73 21C13.5542 21.3031 13.3019 21.5547 12.9982 21.7295C12.6946 21.9044 12.3504 21.9965 12 21.9965C11.6496 21.9965 11.3054 21.9044 11.0018 21.7295C10.6982 21.5547 10.4458 21.3031 10.27 21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      <p style="font-size:12px;color:var(--violet);line-height:1.5;"><strong>Recibirás confirmación</strong> por WhatsApp y un recordatorio 1 hora antes de tu cita.</p>
    </div>
    <button class="btn-primary" onclick="confirmBooking()">✅ Confirmar reserva</button>
  </div>
</div>

<!-- ===== BOOKING SUCCESS ===== -->
<div class="screen" id="booking-success">
  <div class="confetti" id="confetti"></div>

  <!-- Logo CitaDo + punto animado -->
  <div class="success-logo-wrap">
    <div class="success-logo-text">
      <!-- SVG Logo fiel al brandbook -->
      <svg width="180" height="52" viewBox="0 0 180 52" fill="none" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="sg1" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#7C3AED"/>
            <stop offset="50%" stop-color="#4F46E5"/>
            <stop offset="100%" stop-color="#2563EB"/>
          </linearGradient>
        </defs>
        <!-- Cita — negro profundo -->
        <text x="0" y="40" font-family="'Plus Jakarta Sans', sans-serif" font-weight="800" font-size="44" fill="#0B0B14" letter-spacing="-1">Cita</text>
        <!-- D especial con muesca superior izquierda (forma del isotipo) -->
        <!-- Base de la D -->
        <path d="M108 8 L108 44 L120 44 Q140 44 140 26 Q140 8 120 8 Z" fill="url(#sg1)"/>
        <!-- Muesca / corte superior izquierdo que crea la forma de C abierta -->
        <path d="M108 8 L108 22 L120 22 Q126 22 126 26 Q126 30 120 30 L108 30 L108 44" fill="none"/>
        <!-- Recorte blanco interior para crear la forma open-C con el arco -->
        <path d="M116 14 L116 38 L120 38 Q133 38 133 26 Q133 14 120 14 Z" fill="white"/>
        <!-- Parte superior cortada (la muesca) -->
        <rect x="108" y="8" width="14" height="14" fill="white"/>
        <!-- o — gradiente -->
        <text x="142" y="40" font-family="'Plus Jakarta Sans', sans-serif" font-weight="800" font-size="44" fill="url(#sg1)" letter-spacing="-1">o</text>
        <!-- punto — violeta pequeño (luego lo animamos) -->
        <circle id="success-dot-static" cx="172" cy="40" r="5" fill="#7C3AED"/>
      </svg>
    </div>

    <!-- Punto que crece con check adentro -->
    <div class="success-dot-anim">
      <div class="success-dot-circle">
        <svg class="success-check-svg" width="44" height="44" viewBox="0 0 44 44" fill="none">
          <polyline points="8,22 18,32 36,12" stroke="white" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
    </div>
  </div>

  <div class="success-title">¡Reserva Confirmada!</div>
  <div class="success-sub">Tu cita ha sido agendada exitosamente. Nos vemos pronto.</div>
  <div class="success-card">
    <div class="success-card-row">
      <div class="success-icon" style="color:var(--violet);display:flex;"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 21H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="4" y="3" width="16" height="18" rx="1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M9 21V13H15V21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="9" y="7" width="2" height="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><rect x="13" y="7" width="2" height="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="success-info">
        <div class="label">NEGOCIO</div>
        <div class="value">Barbería Urbana</div>
      </div>
    </div>
    <div class="success-card-row">
      <div class="success-icon" style="color:var(--violet);display:flex;"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></div>
      <div class="success-info">
        <div class="label">FECHA Y HORA</div>
        <div class="value">Jueves 19 Jun · 11:30 AM</div>
      </div>
    </div>
    <div class="success-card-row">
      <div class="success-icon" style="color:var(--violet);display:flex;"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="success-info">
        <div class="label">SERVICIO</div>
        <div class="value">Corte de Cabello · RD$350</div>
      </div>
    </div>
    <div class="success-card-row">
      <div class="success-icon" style="color:var(--violet);display:flex;"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2C8.68629 2 6 4.68629 6 8C6 12.4183 12 22 12 22C12 22 18 12.4183 18 8C18 4.68629 15.3137 2 12 2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="8" r="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="success-info">
        <div class="label">UBICACIÓN</div>
        <div class="value">Av. Abraham Lincoln, Piantini</div>
      </div>
    </div>
  </div>
  <button class="btn-primary" style="margin-top:24px;width:100%;" onclick="goTo('my-appointments')">Ver mis citas</button>
  <button class="btn-secondary" style="margin-top:10px;width:100%;" onclick="goTo('home-client')">Volver al inicio</button>
</div>

<!-- ===== MIS CITAS ===== -->
<div class="screen" id="my-appointments">
  <div class="home-header" style="padding-bottom:20px;">
    <div style="display:flex;justify-content:space-between;align-items:center;position:relative;z-index:1;">
      <div class="header-logo">Mis Citas</div>
      <button class="header-btn" onclick="goTo('home-client')"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    </div>
  </div>
  <div class="appt-tabs">
    <button class="appt-tab active" onclick="switchApptTab(this,'appt-upcoming')">Próximas</button>
    <button class="appt-tab" onclick="switchApptTab(this,'appt-completed')">Completadas</button>
    <button class="appt-tab" onclick="switchApptTab(this,'appt-cancelled')">Canceladas</button>
  </div>
  <div id="appt-upcoming" class="appt-list">
    <div class="appt-card">
      <div class="appt-date-col"><div class="appt-day">19</div><div class="appt-month">JUN</div></div>
      <div class="appt-info">
        <div class="appt-name">Corte de Cabello</div>
        <div class="appt-biz">Barbería Urbana · Miguel Ángel</div>
        <div class="appt-time">11:30 AM · 30 min · RD$350</div>
      </div>
      <div class="appt-status confirmed">Confirmada</div>
    </div>
    <div class="appt-card">
      <div class="appt-date-col"><div class="appt-day">25</div><div class="appt-month">JUN</div></div>
      <div class="appt-info">
        <div class="appt-name">Consulta Psicológica</div>
        <div class="appt-biz">Dra. Ana García</div>
        <div class="appt-time">3:00 PM · 60 min · RD$1,800</div>
      </div>
      <div class="appt-status confirmed">Confirmada</div>
    </div>
  </div>
  <div id="appt-completed" class="appt-list" style="display:none;">
    <div class="appt-card">
      <div class="appt-date-col" style="background:linear-gradient(135deg,#10B981,#059669)"><div class="appt-day">2</div><div class="appt-month">JUN</div></div>
      <div class="appt-info">
        <div class="appt-name">Corte + Barba</div>
        <div class="appt-biz">Barbería Urbana · José Manuel</div>
        <div class="appt-time">10:00 AM · 45 min · RD$550</div>
      </div>
      <div class="appt-status completed">Completada</div>
    </div>
  </div>
  <div id="appt-cancelled" class="appt-list" style="display:none;">
    <div class="appt-card">
      <div class="appt-date-col" style="background:linear-gradient(135deg,#EF4444,#DC2626)"><div class="appt-day">15</div><div class="appt-month">MAY</div></div>
      <div class="appt-info">
        <div class="appt-name">Manicure & Pedicure</div>
        <div class="appt-biz">Studio Glow</div>
        <div class="appt-time">2:30 PM · 90 min · RD$1,200</div>
      </div>
      <div class="appt-status cancelled">Cancelada</div>
    </div>
  </div>
  <div class="bottom-nav">
    <button class="nav-item" onclick="showClientTab(this,'home-client')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Inicio</span>
    </button>
    <button class="nav-item" onclick="showClientTab(this,'explore')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 20L16.65 16.65" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Explorar</span>
    </button>
    <button class="nav-center-btn"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item active">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span><span class="nav-label">Mis citas</span>
    </button>
    <button class="nav-item">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="8" r="4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 20C4 17.7909 7.58172 16 12 16C16.4183 16 20 17.7909 20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Perfil</span>
    </button>
  </div>
</div>

<!-- ===== BIZ REGISTRO ===== -->
<div class="screen" id="biz-register">
  <div class="biz-step-header">
    <button class="back-btn" onclick="goBack()">← Volver</button>
    <div class="biz-step-num" id="biz-step-num">PASO 1 DE 5</div>
    <div class="biz-step-title" id="biz-step-title">Datos de tu negocio</div>
    <div class="biz-step-sub" id="biz-step-sub">Cuéntanos sobre ti</div>
    <div class="biz-steps-bar">
      <div class="biz-step-bar active" id="bsb-1"></div>
      <div class="biz-step-bar" id="bsb-2"></div>
      <div class="biz-step-bar" id="bsb-3"></div>
      <div class="biz-step-bar" id="bsb-4"></div>
      <div class="biz-step-bar" id="bsb-5"></div>
    </div>
  </div>
  <div class="biz-register-body" id="biz-step-content">
    <!-- step content -->
  </div>
</div>

<!-- ===== HOME BUSINESS ===== -->
<div class="screen" id="home-biz">
  <div class="biz-header">
    <div class="biz-header-top">
      <div class="biz-logo">CitaDo<span class="biz-dot">.</span></div>
      <div class="header-actions">
        <button class="header-btn" style="background:rgba(255,255,255,0.08);"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18 9C18 5.68629 15.3137 3 12 3C8.68629 3 6 5.68629 6 9C6 13.5 4 15 4 15H20C20 15 18 13.5 18 9Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M13.73 21C13.5542 21.3031 13.3019 21.5547 12.9982 21.7295C12.6946 21.9044 12.3504 21.9965 12 21.9965C11.6496 21.9965 11.3054 21.9044 11.0018 21.7295C10.6982 21.5547 10.4458 21.3031 10.27 21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
        <button class="header-btn" style="background:rgba(255,255,255,0.08);"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M19.4 15C19.1277 15.6171 19.2583 16.3378 19.73 16.82L19.79 16.88C20.1656 17.2551 20.3766 17.7642 20.3766 18.295C20.3766 18.8258 20.1656 19.3349 19.79 19.71C19.4149 20.0856 18.9058 20.2966 18.375 20.2966C17.8442 20.2966 17.3351 20.0856 16.96 19.71L16.9 19.65C16.4178 19.1783 15.6971 19.0477 15.08 19.32C14.4755 19.5791 14.0826 20.1724 14.08 20.83V21C14.08 22.1046 13.1846 23 12.08 23C10.9754 23 10.08 22.1046 10.08 21V20.91C10.0642 20.233 9.63587 19.6339 9 19.4C8.38291 19.1277 7.66219 19.2583 7.18 19.73L7.12 19.79C6.74486 20.1656 6.23577 20.3766 5.705 20.3766C5.17423 20.3766 4.66514 20.1656 4.29 19.79C3.91435 19.4149 3.70343 18.9058 3.70343 18.375C3.70343 17.8442 3.91435 17.3351 4.29 16.96L4.35 16.9C4.82167 16.4178 4.95235 15.6971 4.68 15.08C4.42093 14.4755 3.82764 14.0826 3.17 14.08H3C1.89543 14.08 1 13.1846 1 12.08C1 10.9754 1.89543 10.08 3 10.08H3.09C3.76698 10.0642 4.36611 9.63587 4.6 9C4.87235 8.38291 4.74167 7.66219 4.27 7.18L4.21 7.12C3.83435 6.74486 3.62343 6.23577 3.62343 5.705C3.62343 5.17423 3.83435 4.66514 4.21 4.29C4.58514 3.91435 5.09423 3.70343 5.625 3.70343C6.15577 3.70343 6.66486 3.91435 7.04 4.29L7.1 4.35C7.58219 4.82167 8.30291 4.95235 8.92 4.68H9C9.60447 4.42093 9.99738 3.82764 10 3.17V3C10 1.89543 10.8954 1 12 1C13.1046 1 14 1.89543 14 3V3.09C14.0026 3.74764 14.3955 4.34093 15 4.6C15.6171 4.87235 16.3378 4.74167 16.82 4.27L16.88 4.21C17.2551 3.83435 17.7642 3.62343 18.295 3.62343C18.8258 3.62343 19.3349 3.83435 19.71 4.21C20.0856 4.58514 20.2966 5.09423 20.2966 5.625C20.2966 6.15577 20.0856 6.66486 19.71 7.04L19.65 7.1C19.1783 7.58219 19.0477 8.30291 19.32 8.92V9C19.5791 9.60447 20.1724 9.99738 20.83 10H21C22.1046 10 23 10.8954 23 12C23 13.1046 22.1046 14 21 14H20.91C20.2524 14.0026 19.6591 14.3955 19.4 15Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
      </div>
    </div>
    <div class="biz-greeting">Lunes, 8 de junio 2026</div>
    <div class="biz-title">Hola, Barbería Urbana </div>
  </div>

  <div class="kpi-row">
    <div class="kpi-item">
      <div class="kpi-icon" style="color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></div>
      <div class="kpi-value">8</div>
      <div class="kpi-label">Citas hoy</div>
    </div>
    <div class="kpi-item">
      <div class="kpi-icon" style="color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="9" cy="8" r="3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 20C2 17.7909 5.13401 16 9 16C12.866 16 16 17.7909 16 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.5 5C16.8807 5 18 6.11929 18 7.5C18 8.88071 16.8807 10 15.5 10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M18 14.5C20.0929 15.1255 21.5 16.4325 21.5 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="kpi-value">3</div>
      <div class="kpi-label">Clientes nuevos</div>
    </div>
    <div class="kpi-item">
      <div class="kpi-icon" style="color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="2" y="5" width="20" height="14" rx="2" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 10H22" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="kpi-value" style="font-size:16px;">48K</div>
      <div class="kpi-label">Ingresos mes</div>
    </div>
    <div class="kpi-item">
      <div class="kpi-icon" style="color:var(--violet);"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18 20V10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 20V4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M6 20V14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="kpi-value">92%</div>
      <div class="kpi-label">Asistencia</div>
    </div>
  </div>

  <!-- Asistente Card -->
  <div class="asistente-card">
    <div class="asistente-header">
      <div class="asistente-avatar" style="color:white;"><svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div>
        <div class="asistente-title">Asistente CitaDo</div>
        <div class="asistente-sub">Trabajando por ti las 24 horas</div>
      </div>
      <div class="asistente-pulse"></div>
    </div>
    <div class="asistente-stats">
      <div class="asist-stat">
        <div class="asist-stat-num">12</div>
        <div class="asist-stat-label">Confirmaciones hoy</div>
      </div>
      <div class="asist-stat">
        <div class="asist-stat-num">8</div>
        <div class="asist-stat-label">Recordatorios</div>
      </div>
      <div class="asist-stat">
        <div class="asist-stat-num">5</div>
        <div class="asist-stat-label">Seguimientos</div>
      </div>
      <div class="asist-stat highlight">
        <div class="asist-stat-num">3.5h</div>
        <div class="asist-stat-label">Tiempo ahorrado</div>
      </div>
    </div>
  </div>

  <!-- Agenda hoy -->
  <div class="section-header">
    <span class="section-title">Agenda de hoy</span>
    <span class="section-link" onclick="showBizTab(null,'agenda')">Ver agenda →</span>
  </div>
  <div class="list-cards" style="padding: 0 20px;">
    <div class="list-card">
      <div class="list-card-icon" style="background:rgba(124,58,237,0.1);color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="list-card-info">
        <div class="list-card-name">Carlos Medina</div>
        <div class="list-card-sub">Corte de Cabello · Miguel Ángel</div>
        <div class="list-card-meta">
          <span style="font-size:12px;font-weight:700;color:var(--black);">9:00 AM</span>
          <span class="tag">Confirmada</span>
        </div>
      </div>
    </div>
    <div class="list-card">
      <div class="list-card-icon" style="background:rgba(37,99,235,0.1);color:var(--blue);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="list-card-info">
        <div class="list-card-name">Luis Fernández</div>
        <div class="list-card-sub">Corte + Barba · José Manuel</div>
        <div class="list-card-meta">
          <span style="font-size:12px;font-weight:700;color:var(--black);">10:30 AM</span>
          <span class="tag" style="background:rgba(37,99,235,0.1);color:var(--blue);">Pendiente</span>
        </div>
      </div>
    </div>
  </div>

  <!-- Quick Actions -->
  <div class="section-header" style="margin-top:4px;">
    <span class="section-title">Acciones rápidas</span>
  </div>
  <div class="quick-actions">
    <button class="quick-action" onclick="showBizTab(null,'agenda')">
      <div class="qa-icon" style="color:var(--violet);"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></div>
      <div class="qa-title">Ver Agenda</div>
      <div class="qa-sub">8 citas hoy</div>
    </button>
    <button class="quick-action" onclick="showBizTab(null,'clients')">
      <div class="qa-icon" style="color:var(--violet);"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="9" cy="8" r="3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 20C2 17.7909 5.13401 16 9 16C12.866 16 16 17.7909 16 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.5 5C16.8807 5 18 6.11929 18 7.5C18 8.88071 16.8807 10 15.5 10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M18 14.5C20.0929 15.1255 21.5 16.4325 21.5 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="qa-title">Clientes</div>
      <div class="qa-sub">47 activos</div>
    </button>
    <button class="quick-action" onclick="showBizTab(null,'asistente')">
      <div class="qa-icon" style="color:var(--violet);"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="qa-title">Asistente</div>
      <div class="qa-sub">5 activos</div>
    </button>
    <button class="quick-action" onclick="showBizTab(null,'reportes')">
      <div class="qa-icon" style="color:var(--violet);"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M18 20V10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 20V4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M6 20V14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="qa-title">Reportes</div>
      <div class="qa-sub">Ver métricas</div>
    </button>
  </div>

  <div class="bottom-nav-biz">
    <button class="nav-item-biz active" onclick="showBizTab(this,'home-biz')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Inicio</span>
    </button>
    <button class="nav-item-biz" onclick="showBizTab(this,'agenda')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span><span class="nav-label">Agenda</span>
    </button>
    <button class="nav-center-biz"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'clients')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="9" cy="8" r="3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 20C2 17.7909 5.13401 16 9 16C12.866 16 16 17.7909 16 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.5 5C16.8807 5 18 6.11929 18 7.5C18 8.88071 16.8807 10 15.5 10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M18 14.5C20.0929 15.1255 21.5 16.4325 21.5 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Clientes</span>
    </button>
    <button class="nav-item-biz" onclick="showBizTab(this,'asistente')">
      <span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Asistente</span>
    </button>
  </div>
</div>

<!-- ===== AGENDA ===== -->
<div class="screen" id="agenda">
  <div class="agenda-header">
    <button class="back-btn" onclick="showBizTab(null,'home-biz')">← Inicio</button>
    <div class="agenda-title" style="margin-top:16px;">Agenda</div>
    <div class="agenda-view-tabs">
      <button class="view-tab active" onclick="switchAgendaView(this,'view-dia')">Día</button>
      <button class="view-tab" onclick="switchAgendaView(this,'view-semana')">Semana</button>
      <button class="view-tab" onclick="switchAgendaView(this,'view-mes')">Mes</button>
    </div>
  </div>

  <!-- ---- VISTA DÍA ---- -->
  <div id="view-dia">
    <div class="agenda-date-scroll">
      <div class="date-pill" onclick="selectDatePill(this)"><div class="d-day">DOM</div><div class="d-num">7</div></div>
      <div class="date-pill active" onclick="selectDatePill(this)"><div class="d-day">LUN</div><div class="d-num">8</div></div>
      <div class="date-pill" onclick="selectDatePill(this)"><div class="d-day">MAR</div><div class="d-num">9</div></div>
      <div class="date-pill" onclick="selectDatePill(this)"><div class="d-day">MIÉ</div><div class="d-num">10</div></div>
      <div class="date-pill" onclick="selectDatePill(this)"><div class="d-day">JUE</div><div class="d-num">11</div></div>
      <div class="date-pill" onclick="selectDatePill(this)"><div class="d-day">VIE</div><div class="d-num">12</div></div>
      <div class="date-pill" onclick="selectDatePill(this)"><div class="d-day">SÁB</div><div class="d-num">13</div></div>
    </div>
    <div class="agenda-items">
      <div class="agenda-item confirmed">
        <div class="agenda-time-col"><div class="agenda-time">9:00</div><div class="agenda-dur">30 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Carlos Medina</div><div class="agenda-service">Corte de Cabello · Miguel Ángel</div></div>
        <div class="agenda-badge confirmed">Confirmada</div>
      </div>
      <div class="agenda-item pending">
        <div class="agenda-time-col"><div class="agenda-time">10:30</div><div class="agenda-dur">45 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Luis Fernández</div><div class="agenda-service">Corte + Barba · José Manuel</div></div>
        <div class="agenda-badge pending">Pendiente</div>
      </div>
      <div class="agenda-item confirmed">
        <div class="agenda-time-col"><div class="agenda-time">12:00</div><div class="agenda-dur">30 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Roberto Sánchez</div><div class="agenda-service">Afeitado Clásico · Miguel Ángel</div></div>
        <div class="agenda-badge confirmed">Confirmada</div>
      </div>
      <div class="agenda-item confirmed">
        <div class="agenda-time-col"><div class="agenda-time">2:00</div><div class="agenda-dur">45 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Andrés Pérez</div><div class="agenda-service">Corte + Barba · José Manuel</div></div>
        <div class="agenda-badge confirmed">Confirmada</div>
      </div>
      <div class="agenda-item cancelled">
        <div class="agenda-time-col"><div class="agenda-time">3:30</div><div class="agenda-dur">30 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Miguel Torres</div><div class="agenda-service">Corte de Cabello · Miguel Ángel</div></div>
        <div class="agenda-badge cancelled">Cancelada</div>
      </div>
      <div class="agenda-item confirmed">
        <div class="agenda-time-col"><div class="agenda-time">4:30</div><div class="agenda-dur">60 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Freddy Mejía</div><div class="agenda-service">Tratamiento Capilar · Miguel Ángel</div></div>
        <div class="agenda-badge confirmed">Confirmada</div>
      </div>
    </div>
  </div>

  <!-- ---- VISTA SEMANA ---- -->
  <div id="view-semana" style="display:none;">
    <div style="background:white;padding:10px 16px 6px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid var(--gray-mid);">
      <button style="background:none;border:none;font-size:18px;color:var(--violet);cursor:pointer;padding:4px 8px;">‹</button>
      <span style="font-size:13px;font-weight:700;color:var(--black);">8 – 14 jun 2026</span>
      <button style="background:none;border:none;font-size:18px;color:var(--violet);cursor:pointer;padding:4px 8px;">›</button>
    </div>
    <div class="week-grid">
      <!-- Header días -->
      <div class="week-header-row">
        <div></div>
        <div class="week-day-col"><span class="week-day-name">DOM</span><span class="week-day-num">7</span></div>
        <div class="week-day-col"><span class="week-day-name">LUN</span><span class="week-day-num today">8</span></div>
        <div class="week-day-col"><span class="week-day-name">MAR</span><span class="week-day-num">9</span></div>
        <div class="week-day-col"><span class="week-day-name">MIÉ</span><span class="week-day-num">10</span></div>
        <div class="week-day-col"><span class="week-day-name">JUE</span><span class="week-day-num">11</span></div>
        <div class="week-day-col"><span class="week-day-name">VIE</span><span class="week-day-num">12</span></div>
        <div class="week-day-col"><span class="week-day-name">SÁB</span><span class="week-day-num">13</span></div>
      </div>
      <!-- Cuerpo con horas -->
      <div class="week-body" id="week-body">
        <div class="week-time-col">
          <div class="week-hour-label">8 AM</div>
          <div class="week-hour-label">9 AM</div>
          <div class="week-hour-label">10 AM</div>
          <div class="week-hour-label">11 AM</div>
          <div class="week-hour-label">12 PM</div>
          <div class="week-hour-label">1 PM</div>
          <div class="week-hour-label">2 PM</div>
          <div class="week-hour-label">3 PM</div>
          <div class="week-hour-label">4 PM</div>
          <div class="week-hour-label">5 PM</div>
        </div>
        <!-- DOM -->
        <div class="week-day-events" id="wde-0">
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
        </div>
        <!-- LUN (hoy) -->
        <div class="week-day-events" id="wde-1" style="background:rgba(124,58,237,0.02);">
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-event confirmed" style="top:52px;height:26px;">Carlos M.<br>Corte</div>
          <div class="week-event pending" style="top:130px;height:39px;">Luis F.<br>C+Barba</div>
          <div class="week-event confirmed" style="top:208px;height:26px;">Roberto S.</div>
          <div class="week-event confirmed" style="top:312px;height:39px;">Andrés P.</div>
          <div class="week-event cancelled" style="top:390px;height:26px;">Miguel T.</div>
          <div class="week-event confirmed" style="top:442px;height:52px;">Freddy M.<br>Tratamiento</div>
        </div>
        <!-- MAR -->
        <div class="week-day-events" id="wde-2">
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-event confirmed" style="top:78px;height:26px;">Juan P.</div>
          <div class="week-event confirmed" style="top:156px;height:26px;">Pedro R.</div>
          <div class="week-event pending" style="top:364px;height:26px;">Mario D.</div>
        </div>
        <!-- MIÉ -->
        <div class="week-day-events" id="wde-3">
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-event confirmed" style="top:52px;height:26px;">Omar V.</div>
          <div class="week-event confirmed" style="top:234px;height:26px;">Ramón J.</div>
          <div class="week-event confirmed" style="top:312px;height:39px;">Samuel A.</div>
        </div>
        <!-- JUE -->
        <div class="week-day-events" id="wde-4">
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-event confirmed" style="top:104px;height:26px;">Erick N.</div>
          <div class="week-event pending" style="top:182px;height:39px;">Felipe G.</div>
          <div class="week-event cancelled" style="top:416px;height:26px;">Wilkin B.</div>
        </div>
        <!-- VIE -->
        <div class="week-day-events" id="wde-5">
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-event confirmed" style="top:52px;height:26px;">Ramón S.</div>
          <div class="week-event confirmed" style="top:156px;height:26px;">José A.</div>
          <div class="week-event confirmed" style="top:260px;height:26px;">Marcos L.</div>
          <div class="week-event confirmed" style="top:364px;height:26px;">Héctor V.</div>
        </div>
        <!-- SÁB -->
        <div class="week-day-events" id="wde-6">
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div><div class="week-hour-line"></div>
          <div class="week-event confirmed" style="top:52px;height:26px;">Diego M.</div>
          <div class="week-event confirmed" style="top:130px;height:26px;">Luis V.</div>
          <div class="week-event confirmed" style="top:208px;height:39px;">Carlos R.</div>
          <div class="week-event pending" style="top:286px;height:26px;">Andrés M.</div>
          <div class="week-event confirmed" style="top:364px;height:26px;">Pedro L.</div>
        </div>
      </div>
    </div>
  </div>

  <!-- ---- VISTA MES ---- -->
  <div id="view-mes" style="display:none;padding-bottom:16px;">
    <div style="background:white;padding:12px 16px 8px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid var(--gray-mid);">
      <button style="background:none;border:none;font-size:18px;color:var(--violet);cursor:pointer;padding:4px 8px;">‹</button>
      <span style="font-size:15px;font-weight:800;color:var(--black);">Junio 2026</span>
      <button style="background:none;border:none;font-size:18px;color:var(--violet);cursor:pointer;padding:4px 8px;">›</button>
    </div>
    <div class="month-grid-wrap">
      <div class="month-header-row">
        <div class="month-day-name">D</div><div class="month-day-name">L</div><div class="month-day-name">M</div>
        <div class="month-day-name">M</div><div class="month-day-name">J</div><div class="month-day-name">V</div><div class="month-day-name">S</div>
      </div>
      <div class="month-grid" id="month-grid"></div>
    </div>
    <div class="month-legend">
      <div class="legend-item"><div class="legend-dot" style="background:var(--violet)"></div>Confirmada</div>
      <div class="legend-item"><div class="legend-dot" style="background:var(--blue)"></div>Pendiente</div>
      <div class="legend-item"><div class="legend-dot" style="background:#9CA3AF"></div>Cancelada</div>
    </div>
    <!-- Resumen del día seleccionado -->
    <div style="padding:12px 16px 0;">
      <div style="font-size:12px;font-weight:700;color:var(--gray-text);margin-bottom:10px;">LUNES 8 JUN — 6 CITAS</div>
      <div class="agenda-item confirmed" style="margin-bottom:8px;">
        <div class="agenda-time-col"><div class="agenda-time">9:00</div><div class="agenda-dur">30 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Carlos Medina</div><div class="agenda-service">Corte de Cabello</div></div>
        <div class="agenda-badge confirmed">Confirmada</div>
      </div>
      <div class="agenda-item pending">
        <div class="agenda-time-col"><div class="agenda-time">10:30</div><div class="agenda-dur">45 min</div></div>
        <div class="agenda-info"><div class="agenda-client">Luis Fernández</div><div class="agenda-service">Corte + Barba</div></div>
        <div class="agenda-badge pending">Pendiente</div>
      </div>
    </div>
  </div>

  <div class="bottom-nav-biz">
    <button class="nav-item-biz" onclick="showBizTab(this,'home-biz')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Inicio</span></button>
    <button class="nav-item-biz active" onclick="showBizTab(this,'agenda')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span><span class="nav-label">Agenda</span></button>
    <button class="nav-center-biz"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'clients')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="9" cy="8" r="3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 20C2 17.7909 5.13401 16 9 16C12.866 16 16 17.7909 16 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.5 5C16.8807 5 18 6.11929 18 7.5C18 8.88071 16.8807 10 15.5 10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M18 14.5C20.0929 15.1255 21.5 16.4325 21.5 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Clientes</span></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'asistente')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Asistente</span></button>
  </div>
</div>

<!-- ===== CLIENTES ===== -->
<div class="screen" id="clients">
  <div class="clients-header">
    <button class="back-btn" onclick="showBizTab(null,'home-biz')">← Inicio</button>
    <div class="clients-title" style="margin-top:16px;">Clientes</div>
    <div style="font-size:13px;color:rgba(255,255,255,0.5);margin-top:4px;">47 clientes activos</div>
  </div>
  <div style="padding:14px 20px;background:white;">
    <div class="search-bar" style="background:var(--gray-light);margin-top:0;">
      <span class="search-icon" style="color:var(--violet);display:flex;"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="11" cy="11" r="7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 20L16.65 16.65" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span>
      <input type="text" placeholder="Buscar cliente...">
    </div>
  </div>
  <div class="segment-chips">
    <button class="chip active">Todos</button>
    <button class="chip" onclick="this.parentNode.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));this.classList.add('active')">VIP</button>
    <button class="chip" onclick="this.parentNode.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));this.classList.add('active')">Frecuentes</button>
    <button class="chip" onclick="this.parentNode.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));this.classList.add('active')">Nuevos</button>
    <button class="chip" onclick="this.parentNode.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));this.classList.add('active')">Inactivos</button>
  </div>
  <div class="client-list">
    <div class="client-card">
      <div class="client-avatar">CM</div>
      <div><div class="client-name">Carlos Medina</div><div class="client-meta">12 citas · RD$6,600 total</div></div>
      <div class="client-badge vip">VIP</div>
    </div>
    <div class="client-card">
      <div class="client-avatar" style="background:linear-gradient(135deg,#10B981,#059669)">LF</div>
      <div><div class="client-name">Luis Fernández</div><div class="client-meta">8 citas · RD$4,400 total</div></div>
      <div class="client-badge frecuente">Frecuente</div>
    </div>
    <div class="client-card">
      <div class="client-avatar" style="background:linear-gradient(135deg,#F59E0B,#D97706)">RS</div>
      <div><div class="client-name">Roberto Sánchez</div><div class="client-meta">5 citas · RD$2,750 total</div></div>
      <div class="client-badge frecuente">Frecuente</div>
    </div>
    <div class="client-card">
      <div class="client-avatar" style="background:linear-gradient(135deg,#10B981,#059669)">AP</div>
      <div><div class="client-name">Andrés Pérez</div><div class="client-meta">1 cita · RD$550 total</div></div>
      <div class="client-badge nuevo">Nuevo</div>
    </div>
    <div class="client-card">
      <div class="client-avatar" style="background:linear-gradient(135deg,#6B7280,#4B5563)">MT</div>
      <div><div class="client-name">Miguel Torres</div><div class="client-meta">Última cita: hace 45 días</div></div>
      <div class="client-badge inactivo">Inactivo</div>
    </div>
  </div>
  <div class="bottom-nav-biz">
    <button class="nav-item-biz" onclick="showBizTab(this,'home-biz')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Inicio</span></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'agenda')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span><span class="nav-label">Agenda</span></button>
    <button class="nav-center-biz"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item-biz active" onclick="showBizTab(this,'clients')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="9" cy="8" r="3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 20C2 17.7909 5.13401 16 9 16C12.866 16 16 17.7909 16 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.5 5C16.8807 5 18 6.11929 18 7.5C18 8.88071 16.8807 10 15.5 10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M18 14.5C20.0929 15.1255 21.5 16.4325 21.5 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Clientes</span></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'asistente')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Asistente</span></button>
  </div>
</div>

<!-- ===== ASISTENTE CITADO ===== -->
<div class="screen" id="asistente">
  <div class="asist-header">
    <button class="back-btn" onclick="showBizTab(null,'home-biz')">← Inicio</button>
    <div class="asist-title" style="margin-top:16px;">Asistente CitaDo</div>
    <div class="asist-sub-text">Trabajando por ti 24/7 <svg width="28" height="28" viewBox="0 0 24 24" fill="none" style="color:var(--violet)"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
  </div>
  <!-- KPI Banner -->
  <div style="background:var(--gradient);padding:20px 24px;margin:0;">
    <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:0;text-align:center;">
      <div><div style="font-size:22px;font-weight:800;color:white;">12</div><div style="font-size:10px;color:rgba(255,255,255,0.7);">Confirmaciones</div></div>
      <div><div style="font-size:22px;font-weight:800;color:white;">8</div><div style="font-size:10px;color:rgba(255,255,255,0.7);">Recordatorios</div></div>
      <div><div style="font-size:22px;font-weight:800;color:white;">5</div><div style="font-size:10px;color:rgba(255,255,255,0.7);">Seguimientos</div></div>
      <div><div style="font-size:22px;font-weight:800;color:white;">3.5h</div><div style="font-size:10px;color:rgba(255,255,255,0.7);">Ahorrado</div></div>
    </div>
  </div>
  <div class="asist-section-title">AUTOMATIZACIONES</div>
  <div class="asist-toggles">
    <div class="asist-toggle-item">
      <div class="asist-toggle-left">
        <div class="asist-toggle-icon" style="color:var(--violet);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 6L9 17L4 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div><div class="asist-toggle-name">Confirmación automática</div><div class="asist-toggle-sub">Al reservar una cita</div></div>
      </div>
      <button class="toggle-switch on" onclick="this.classList.toggle('on')"></button>
    </div>
    <div class="asist-toggle-item">
      <div class="asist-toggle-left">
        <div class="asist-toggle-icon" style="color:var(--violet);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V12L15 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div><div class="asist-toggle-name">Recordatorio de cita</div><div class="asist-toggle-sub">24h y 1h antes</div></div>
      </div>
      <button class="toggle-switch on" onclick="this.classList.toggle('on')"></button>
    </div>
    <div class="asist-toggle-item">
      <div class="asist-toggle-left">
        <div class="asist-toggle-icon" style="color:var(--violet);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none"><path d="M21 15C21 15.5304 20.7893 16.0391 20.4142 16.4142C20.0391 16.7893 19.5304 17 19 17H7L3 21V5C3 4.46957 3.21071 3.96086 3.58579 3.58579C3.96086 3.21071 4.46957 3 5 3H19C19.5304 3 20.0391 3.21071 20.4142 3.58579C20.7893 3.96086 21 4.46957 21 5V15Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div><div class="asist-toggle-name">Seguimiento posterior</div><div class="asist-toggle-sub">2h después de la cita</div></div>
      </div>
      <button class="toggle-switch on" onclick="this.classList.toggle('on')"></button>
    </div>
    <div class="asist-toggle-item">
      <div class="asist-toggle-left">
        <div class="asist-toggle-icon" style="color:var(--violet);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div><div class="asist-toggle-name">Solicitar reseña</div><div class="asist-toggle-sub">Post cita completada</div></div>
      </div>
      <button class="toggle-switch on" onclick="this.classList.toggle('on')"></button>
    </div>
    <div class="asist-toggle-item">
      <div class="asist-toggle-left">
        <div class="asist-toggle-icon" style="color:var(--violet);"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M23 4V10H17" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M1 20V14H7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3.51 9C4.01717 7.56678 4.87913 6.28542 6.01547 5.27543C7.1518 4.26545 8.52547 3.55976 10.0083 3.22426C11.4911 2.88875 13.0348 2.93434 14.4952 3.35677C15.9556 3.77921 17.2853 4.56471 18.36 5.64L23 10M1 14L5.64 18.36C6.71475 19.4353 8.04437 20.2208 9.50481 20.6432C10.9652 21.0657 12.5089 21.1112 13.9917 20.7757C15.4745 20.4402 16.8482 19.7346 17.9845 18.7246C19.1209 17.7146 19.9828 16.4332 20.49 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div><div class="asist-toggle-name">Reactivar inactivos</div><div class="asist-toggle-sub">Clientes sin cita por 30+ días</div></div>
      </div>
      <button class="toggle-switch" onclick="this.classList.toggle('on')"></button>
    </div>
  </div>
  <div class="asist-section-title" style="margin-top:8px;">ACTIVIDAD EN TIEMPO REAL</div>
  <div class="activity-log">
    <div class="log-item">
      <div class="log-icon" style="color:var(--violet);display:flex;"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 6L9 17L4 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="log-text"><strong>Carlos Medina</strong> — Confirmación enviada para cita del 8 jun.</div>
      <div class="log-time">9:02 AM</div>
      <div class="log-status" style="color:#10B981;display:flex;"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 6L9 17L4 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
    </div>
    <div class="log-item">
      <div class="log-icon" style="color:var(--violet);display:flex;"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 7V12L15 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="log-text"><strong>Luis Fernández</strong> — Recordatorio enviado (cita en 1 hora)</div>
      <div class="log-time">9:30 AM</div>
      <div class="log-status" style="color:#10B981;display:flex;"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 6L9 17L4 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
    </div>
    <div class="log-item">
      <div class="log-icon" style="color:var(--violet);display:flex;"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="log-text"><strong>Roberto Sánchez</strong> — Solicitud de reseña enviada</div>
      <div class="log-time">8:45 AM</div>
      <div class="log-status" style="color:#10B981;display:flex;"><svg width="14" height="14" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M20 6L9 17L4 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
    </div>
    <div class="log-item">
      <div class="log-icon" style="color:var(--violet);display:flex;"><svg width="16" height="16" viewBox="0 0 24 24" fill="none"><path d="M21 15C21 15.5304 20.7893 16.0391 20.4142 16.4142C20.0391 16.7893 19.5304 17 19 17H7L3 21V5C3 4.46957 3.21071 3.96086 3.58579 3.58579C3.96086 3.21071 4.46957 3 5 3H19C19.5304 3 20.0391 3.21071 20.4142 3.58579C20.7893 3.96086 21 4.46957 21 5V15Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="log-text"><strong>Andrés Pérez</strong> — Seguimiento post-cita enviado. Mensaje leído.</div>
      <div class="log-time">8:10 AM</div>
      <div class="log-status" style="color:#6B7280;font-size:12px;"></div>
    </div>
    <div class="log-item">
      <div class="log-icon" style="color:var(--violet);display:flex;"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M23 4V10H17" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M1 20V14H7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3.51 9C4.01717 7.56678 4.87913 6.28542 6.01547 5.27543C7.1518 4.26545 8.52547 3.55976 10.0083 3.22426C11.4911 2.88875 13.0348 2.93434 14.4952 3.35677C15.9556 3.77921 17.2853 4.56471 18.36 5.64L23 10M1 14L5.64 18.36C6.71475 19.4353 8.04437 20.2208 9.50481 20.6432C10.9652 21.0657 12.5089 21.1112 13.9917 20.7757C15.4745 20.4402 16.8482 19.7346 17.9845 18.7246C19.1209 17.7146 19.9828 16.4332 20.49 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
      <div class="log-text"><strong>Miguel Torres</strong> — Reactivación: "¡Te echamos de menos!"</div>
      <div class="log-time">Ayer</div>
      <div class="log-status" style="color:#6B7280;font-size:12px;">✉</div>
    </div>
  </div>
  <div class="bottom-nav-biz" style="background:rgba(11,11,20,0.95);backdrop-filter:blur(10px);">
    <button class="nav-item-biz" onclick="showBizTab(this,'home-biz')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Inicio</span></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'agenda')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span><span class="nav-label">Agenda</span></button>
    <button class="nav-center-biz"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'clients')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="9" cy="8" r="3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 20C2 17.7909 5.13401 16 9 16C12.866 16 16 17.7909 16 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.5 5C16.8807 5 18 6.11929 18 7.5C18 8.88071 16.8807 10 15.5 10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M18 14.5C20.0929 15.1255 21.5 16.4325 21.5 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Clientes</span></button>
    <button class="nav-item-biz active" onclick="showBizTab(this,'asistente')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Asistente</span></button>
  </div>
</div>

<!-- ===== REPORTES ===== -->
<div class="screen" id="reportes">
  <div class="reportes-header">
    <button class="back-btn" onclick="showBizTab(null,'home-biz')">← Inicio</button>
    <div class="reportes-title" style="margin-top:16px;">Reportes</div>
  </div>
  <div class="period-chips">
    <button class="chip active">Semana</button>
    <button class="chip" onclick="this.parentNode.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));this.classList.add('active')">Mes</button>
    <button class="chip" onclick="this.parentNode.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));this.classList.add('active')">Año</button>
  </div>
  <div class="metric-cards">
    <div class="metric-card">
      <div class="metric-card-header">
        <span class="metric-card-title">INGRESOS DEL MES</span>
        <span class="metric-card-trend up">↑ +18%</span>
      </div>
      <div class="metric-big">RD$48,250</div>
      <div class="metric-sub">vs RD$40,890 mes anterior</div>
      <div class="bar-chart">
        <div class="bar" style="height:45%"><span class="bar-label">Ene</span></div>
        <div class="bar" style="height:60%"><span class="bar-label">Feb</span></div>
        <div class="bar" style="height:52%"><span class="bar-label">Mar</span></div>
        <div class="bar" style="height:70%"><span class="bar-label">Abr</span></div>
        <div class="bar" style="height:65%"><span class="bar-label">May</span></div>
        <div class="bar highlight" style="height:85%"><span class="bar-label">Jun</span></div>
      </div>
      <div style="height:20px;"></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
      <div class="metric-card">
        <div class="metric-card-header">
          <span class="metric-card-title">RESERVAS</span>
          <span class="metric-card-trend up">↑ +12%</span>
        </div>
        <div class="metric-big" style="font-size:28px;">138</div>
        <div class="metric-sub">este mes</div>
      </div>
      <div class="metric-card">
        <div class="metric-card-header">
          <span class="metric-card-title">ASISTENCIA</span>
          <span class="metric-card-trend up">↑ +3%</span>
        </div>
        <div class="metric-big" style="font-size:28px;">92%</div>
        <div class="metric-sub">tasa de éxito</div>
      </div>
    </div>
    <div class="metric-card">
      <div class="metric-card-header">
        <span class="metric-card-title">SERVICIOS MÁS VENDIDOS</span>
      </div>
      <div class="services-list">
        <div class="service-rank">
          <div class="rank-num">1</div>
          <div class="rank-bar-wrap">
            <div class="rank-name">Corte de Cabello</div>
            <div class="rank-bar-bg"><div class="rank-bar-fill" style="width:85%"></div></div>
          </div>
          <div class="rank-count">68</div>
        </div>
        <div class="service-rank">
          <div class="rank-num">2</div>
          <div class="rank-bar-wrap">
            <div class="rank-name">Corte + Barba</div>
            <div class="rank-bar-bg"><div class="rank-bar-fill" style="width:60%"></div></div>
          </div>
          <div class="rank-count">48</div>
        </div>
        <div class="service-rank">
          <div class="rank-num">3</div>
          <div class="rank-bar-wrap">
            <div class="rank-name">Afeitado Clásico</div>
            <div class="rank-bar-bg"><div class="rank-bar-fill" style="width:30%"></div></div>
          </div>
          <div class="rank-count">22</div>
        </div>
      </div>
    </div>
  </div>
  <div style="height:20px;"></div>
  <div class="bottom-nav-biz">
    <button class="nav-item-biz" onclick="showBizTab(this,'home-biz')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 10.5L12 3L21 10.5V20C21 20.5523 20.5523 21 20 21H15V15.5C15 15.2239 14.7761 15 14.5 15H9.5C9.22386 15 9 15.2239 9 15.5V21H4C3.44772 21 3 20.5523 3 20V10.5Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Inicio</span></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'agenda')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="5" width="18" height="17" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 10H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M16 3V7" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8" cy="15" r="1" fill="currentColor"/><circle cx="12" cy="15" r="1" fill="currentColor"/><circle cx="16" cy="15" r="1" fill="currentColor"/></svg></span><span class="nav-label">Agenda</span></button>
    <button class="nav-center-biz"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="12" cy="12" r="9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 8V16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 12H16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'clients')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><circle cx="9" cy="8" r="3.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M2 20C2 17.7909 5.13401 16 9 16C12.866 16 16 17.7909 16 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M15.5 5C16.8807 5 18 6.11929 18 7.5C18 8.88071 16.8807 10 15.5 10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M18 14.5C20.0929 15.1255 21.5 16.4325 21.5 18" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Clientes</span></button>
    <button class="nav-item-biz" onclick="showBizTab(this,'asistente')"><span class="nav-icon"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></span><span class="nav-label">Asistente</span></button>
  </div>
</div>

</div><!-- /phone -->

<script>
// ============ NAVIGATION ============
let history = [];

function goTo(screenId) {
  const current = document.querySelector('.screen.active');
  if (current && current.id !== screenId) {
    history.push(current.id);
    current.classList.add('slide-back');
    current.classList.remove('active');
    setTimeout(() => current.classList.remove('slide-back'), 400);
  }
  const next = document.getElementById(screenId);
  if (next) {
    next.scrollTop = 0;
    next.classList.add('active');
  }
}

function goBack() {
  if (history.length === 0) return goTo('welcome');
  const prev = history.pop();
  const current = document.querySelector('.screen.active');
  if (current) { current.classList.remove('active'); }
  const target = document.getElementById(prev);
  if (target) { target.classList.add('active'); target.scrollTop = 0; }
}

// ============ SPLASH → WELCOME ============
setTimeout(() => goTo('welcome'), 2000);

// ============ CLIENT ENTRY ============
function enterClientApp() {
  const name = document.getElementById('client-name-input').value || 'Vanessa';
  document.getElementById('client-name').textContent = name;
  goTo('home-client');
}

// ============ OPTION SELECTION ============
function selectOption(el) {
  el.closest('.option-grid').querySelectorAll('.option-card').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
}
function selectProf(el) {
  el.closest('.booking-body').querySelectorAll('.prof-option').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
}
function selectTime(el) {
  if (el.classList.contains('unavailable')) return;
  el.closest('.booking-body').querySelectorAll('.time-slot').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
}

// ============ TABS ============
function switchTab(btn, contentId) {
  btn.closest('.profile-tabs').querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
  document.getElementById(contentId).classList.add('active');
}
function switchApptTab(btn, listId) {
  btn.closest('.appt-tabs').querySelectorAll('.appt-tab').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  document.querySelectorAll('.appt-list').forEach(l => l.style.display = 'none');
  document.getElementById(listId).style.display = 'flex';
}

// ============ CLIENT NAV ============
function showClientTab(btn, screenId) {
  if (btn) {
    btn.closest('.bottom-nav').querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
    btn.classList.add('active');
  }
  goTo(screenId);
}

// ============ BIZ NAV ============
function showBizTab(btn, screenId) {
  goTo(screenId);
  if (btn) {
    setTimeout(() => {
      const nav = document.querySelector('#' + screenId + ' .bottom-nav-biz');
      if (nav) {
        nav.querySelectorAll('.nav-item-biz').forEach(n => n.classList.remove('active'));
        btn.classList.add('active');
      }
    }, 50);
  }
}

// ============ CONFIRM BOOKING ============
function confirmBooking() {
  goTo('booking-success');
  createConfetti();
}

function createConfetti() {
  const container = document.getElementById('confetti');
  container.innerHTML = '';
  const colors = ['#7C3AED','#4F46E5','#2563EB','#F59E0B','#10B981','#EC4899'];
  for (let i = 0; i < 40; i++) {
    const piece = document.createElement('div');
    piece.className = 'confetti-piece';
    piece.style.cssText = `
      left: ${Math.random() * 100}%;
      background: ${colors[Math.floor(Math.random() * colors.length)]};
      animation-delay: ${Math.random() * 0.8}s;
      animation-duration: ${1.5 + Math.random()}s;
      width: ${4 + Math.random() * 8}px;
      height: ${4 + Math.random() * 8}px;
      border-radius: ${Math.random() > 0.5 ? '50%' : '2px'};
    `;
    container.appendChild(piece);
  }
}

// ============ CALENDAR ============
function buildCalendar() {
  const days = document.getElementById('cal-days');
  if (!days) return;
  // June 2026: starts on Monday (day 1 = index 1)
  const startDay = 1; // Monday
  const totalDays = 30;
  const today = 7;
  let html = '';
  // empty cells before first day
  for (let i = 0; i < startDay; i++) html += '<div class="cal-day empty"></div>';
  for (let d = 1; d <= totalDays; d++) {
    let cls = 'cal-day available';
    if (d < today) cls = 'cal-day past';
    if (d === today) cls = 'cal-day available today';
    if (d === 19) cls = 'cal-day selected';
    html += `<div class="${cls}" onclick="selectDay(this)">${d}</div>`;
  }
  days.innerHTML = html;
}
function selectDay(el) {
  if (el.classList.contains('past')) return;
  document.querySelectorAll('.cal-day').forEach(d => d.classList.remove('selected'));
  el.classList.add('selected');
  const btn = document.getElementById('btn-cal-continue');
  if (btn) { btn.disabled = false; btn.style.opacity = '1'; }
}
buildCalendar();

// ============ BIZ REGISTER STEPS ============
let bizStep = 1;
const bizSteps = [
  {
    num: 'PASO 1 DE 5', title: 'Datos de tu negocio', sub: 'Cuéntanos sobre ti',
    html: `
      <div class="form-group"><label class="form-label">Nombre del negocio</label><input class="form-input" placeholder="ej. Barbería Urbana" value="Barbería Urbana"></div>
      <div class="form-group"><label class="form-label">Categoría</label>
        <select class="form-input" style="appearance:none;">
          <option>Barbería</option><option>Belleza</option><option>Psicología</option><option>Spa</option>
        </select>
      </div>
      <div class="form-group"><label class="form-label">Teléfono</label><input class="form-input" placeholder="809-555-0000" value="849-555-0123"></div>
      <div class="form-group"><label class="form-label">Correo electrónico</label><input class="form-input" placeholder="negocio@correo.com"></div>
      <div class="form-group"><label class="form-label">Dirección</label><input class="form-input" placeholder="Av. Abraham Lincoln, Piantini" value="Av. Abraham Lincoln, Piantini"></div>
    `
  },
  {
    num: 'PASO 2 DE 5', title: 'Horarios de atención', sub: 'Cuándo atiende tu negocio',
    html: `
      ${['Lunes','Martes','Miércoles','Jueves','Viernes','Sábado','Domingo'].map((d,i) => `
      <div class="toggle-item">
        <div style="display:flex;align-items:center;gap:10px;">
          <button class="toggle-switch ${i<6?'on':''}" onclick="this.classList.toggle('on')"></button>
          <span style="font-size:14px;font-weight:700;color:var(--black);">${d}</span>
        </div>
        <span style="font-size:13px;color:var(--gray-text);font-weight:600;">${i<6?'9:00 AM – 8:00 PM':'Cerrado'}</span>
      </div>`).join('')}
    `
  },
  {
    num: 'PASO 3 DE 5', title: 'Tus servicios', sub: 'Qué ofreces',
    html: `
      <div style="display:flex;flex-direction:column;gap:12px;">
        ${[['Corte de Cabello','30 min','RD$350'],['Corte + Barba','45 min','RD$550'],['Afeitado Clásico','30 min','RD$400']].map(s => `
        <div class="confirm-card" style="margin-bottom:0;">
          <div style="display:flex;justify-content:space-between;align-items:center;">
            <div>
              <div style="font-size:15px;font-weight:700;color:var(--black);">${s[0]}</div>
              <div style="font-size:12px;color:var(--gray-text);">⏱ ${s[1]}</div>
            </div>
            <div style="font-size:16px;font-weight:800;color:var(--violet);">${s[2]}</div>
          </div>
        </div>`).join('')}
      </div>
      <button class="btn-secondary" style="margin-top:16px;">+ Agregar servicio</button>
    `
  },
  {
    num: 'PASO 4 DE 5', title: 'Tu equipo', sub: 'Agrega tus colaboradores',
    html: `
      <div style="display:flex;flex-direction:column;gap:10px;">
        <div class="prof-option selected">
          <div class="prof-avatar">✂️</div>
          <div><div class="prof-name">Miguel Ángel Reyes</div><div class="prof-role">Barbero Senior</div></div>
        </div>
        <div class="prof-option">
          <div class="prof-avatar" style="background:linear-gradient(135deg,#10B981,#059669);" style="color:var(--violet);"><svg width="22" height="22" viewBox="0 0 24 24" fill="none"><circle cx="6" cy="6" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="6" cy="18" r="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M20 4L8.12 15.88" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M14.47 14.48L20 20" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M8.12 8.12L12 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
          <div><div class="prof-name">José Manuel Torres</div><div class="prof-role">Barbero</div></div>
        </div>
      </div>
      <button class="btn-secondary" style="margin-top:16px;">+ Agregar colaborador</button>
    `
  },
  {
    num: 'PASO 5 DE 5', title: 'Activa tu Asistente', sub: 'Automatiza tu negocio desde el primer día',
    html: `
      <div style="background:var(--black);border-radius:var(--radius);padding:16px;margin-bottom:20px;display:flex;align-items:center;gap:12px;">
        <div style="color:var(--violet);"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="3" y="9" width="18" height="12" rx="3" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5V9" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="12" cy="4" r="1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="8.5" cy="14" r="1.25" fill="currentColor"/><circle cx="15.5" cy="14" r="1.25" fill="currentColor"/><path d="M9 17.5C9 17.5 9.75 18.5 12 18.5C14.25 18.5 15 17.5 15 17.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M3 13H1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M23 13H21" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg></div>
        <div>
          <div style="font-size:14px;font-weight:800;color:white;">Asistente CitaDo</div>
          <div style="font-size:11px;color:rgba(255,255,255,0.5);">Tu empleado digital 24/7</div>
        </div>
        <div style="margin-left:auto;width:8px;height:8px;background:#10B981;border-radius:50;animation:pulse 2s infinite;"></div>
      </div>
      <div class="toggle-item"><div class="toggle-info"><div class="toggle-name">Confirmaciones automáticas</div><div class="toggle-sub">Al momento de reservar</div></div><button class="toggle-switch on" onclick="this.classList.toggle('on')"></button></div>
      <div class="toggle-item"><div class="toggle-info"><div class="toggle-name">⏰ Recordatorios de cita</div><div class="toggle-sub">24h y 1h antes</div></div><button class="toggle-switch on" onclick="this.classList.toggle('on')"></button></div>
      <div class="toggle-item"><div class="toggle-info"><div class="toggle-name"> Seguimiento post-cita</div><div class="toggle-sub">2 horas después</div></div><button class="toggle-switch on" onclick="this.classList.toggle('on')"></button></div>
      <div class="toggle-item"><div class="toggle-info"><div class="toggle-name">⭐ Solicitar reseñas</div><div class="toggle-sub">Post cita completada</div></div><button class="toggle-switch on" onclick="this.classList.toggle('on')"></button></div>
    `
  }
];

function renderBizStep() {
  const s = bizSteps[bizStep - 1];
  document.getElementById('biz-step-num').textContent = s.num;
  document.getElementById('biz-step-title').textContent = s.title;
  document.getElementById('biz-step-sub').textContent = s.sub;
  document.getElementById('biz-step-content').innerHTML = s.html + `
    <button class="btn-primary" style="margin-top:28px;" onclick="${bizStep < 5 ? 'nextBizStep()' : 'goTo(\'home-biz\')'}">
      ${bizStep < 5 ? 'Continuar →' : '¡Lanzar mi negocio!'}
    </button>
    ${bizStep > 1 ? '<button class="btn-secondary" style="margin-top:10px;" onclick="prevBizStep()">← Atrás</button>' : ''}
  `;
  for (let i = 1; i <= 5; i++) {
    const bar = document.getElementById('bsb-' + i);
    if (!bar) continue;
    bar.className = 'biz-step-bar';
    if (i < bizStep) bar.classList.add('done');
    else if (i === bizStep) bar.classList.add('active');
  }
}

function nextBizStep() {
  if (bizStep < 5) { bizStep++; renderBizStep(); document.getElementById('biz-register').scrollTop = 0; }
}
function prevBizStep() {
  if (bizStep > 1) { bizStep--; renderBizStep(); document.getElementById('biz-register').scrollTop = 0; }
}

// ============ FILTER EXPLORE ============
function filterExplore(btn, cat) {
  btn.closest('.filter-row').querySelectorAll('.filter-chip').forEach(c => c.classList.remove('active'));
  btn.classList.add('active');
}

// ============ LOGO SVG helper ============
// Reusable CitaDo SVG logo string
function logoSVG(size, dark) {
  const h = size;
  const scale = h / 52;
  const textColor = dark ? '#0B0B14' : 'white';
  return `<svg width="${Math.round(180*scale)}" height="${h}" viewBox="0 0 180 ${h}" fill="none" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="lg_${dark?'d':'l'}" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#7C3AED"/>
        <stop offset="50%" stop-color="#4F46E5"/>
        <stop offset="100%" stop-color="#2563EB"/>
      </linearGradient>
    </defs>
    <text x="0" y="${Math.round(40*scale)}" font-family="'Plus Jakarta Sans',sans-serif" font-weight="800" font-size="${Math.round(44*scale)}" fill="${textColor}" letter-spacing="-1">Cita</text>
    <path d="M${108*scale} ${8*scale} L${108*scale} ${44*scale} L${120*scale} ${44*scale} Q${140*scale} ${44*scale} ${140*scale} ${26*scale} Q${140*scale} ${8*scale} ${120*scale} ${8*scale} Z" fill="url(#lg_${dark?'d':'l'})"/>
    <path d="M${116*scale} ${14*scale} L${116*scale} ${38*scale} L${120*scale} ${38*scale} Q${133*scale} ${38*scale} ${133*scale} ${26*scale} Q${133*scale} ${14*scale} ${120*scale} ${14*scale} Z" fill="${dark ? 'white' : '#0B0B14'}"/>
    <rect x="${108*scale}" y="${8*scale}" width="${14*scale}" height="${14*scale}" fill="${dark ? 'white' : '#0B0B14'}"/>
    <text x="${142*scale}" y="${Math.round(40*scale)}" font-family="'Plus Jakarta Sans',sans-serif" font-weight="800" font-size="${Math.round(44*scale)}" fill="url(#lg_${dark?'d':'l'})" letter-spacing="-1">o</text>
    <circle cx="${172*scale}" cy="${40*scale}" r="${5*scale}" fill="#7C3AED"/>
  </svg>`;
}
function switchAgendaView(btn, viewId) {
  btn.closest('.agenda-view-tabs').querySelectorAll('.view-tab').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  ['view-dia','view-semana','view-mes'].forEach(id => {
    const el = document.getElementById(id);
    if (el) el.style.display = id === viewId ? 'block' : 'none';
  });
  // scroll agenda to top
  document.getElementById('agenda').scrollTop = 0;
}

function selectDatePill(el) {
  el.closest('.agenda-date-scroll').querySelectorAll('.date-pill').forEach(p => p.classList.remove('active'));
  el.classList.add('active');
}

// ============ MONTH GRID ============
function buildMonthGrid() {
  const grid = document.getElementById('month-grid');
  if (!grid) return;
  // June 2026: starts Monday (index 1 in Sun-start grid = 1 empty cell)
  const startDay = 1;
  const totalDays = 30;
  const today = 8; // LUN 8 jun
  // events per day: {type: count}
  const events = {
    2:[{t:'confirmed'},{t:'confirmed'}],
    3:[{t:'confirmed'},{t:'pending'}],
    4:[{t:'confirmed'}],
    5:[{t:'confirmed'},{t:'confirmed'},{t:'cancelled'}],
    6:[{t:'confirmed'},{t:'pending'}],
    7:[],
    8:[{t:'confirmed'},{t:'confirmed'},{t:'confirmed'},{t:'pending'},{t:'cancelled'}],
    9:[{t:'confirmed'},{t:'confirmed'},{t:'pending'}],
    10:[{t:'confirmed'},{t:'confirmed'},{t:'confirmed'}],
    11:[{t:'confirmed'},{t:'pending'},{t:'cancelled'}],
    12:[{t:'confirmed'},{t:'confirmed'},{t:'confirmed'},{t:'confirmed'}],
    13:[{t:'confirmed'},{t:'confirmed'},{t:'pending'}],
    15:[{t:'confirmed'},{t:'confirmed'}],
    16:[{t:'confirmed'},{t:'pending'}],
    17:[{t:'confirmed'},{t:'confirmed'},{t:'confirmed'}],
    18:[{t:'confirmed'},{t:'pending'}],
    19:[{t:'confirmed'},{t:'confirmed'},{t:'confirmed'},{t:'confirmed'}],
    20:[{t:'confirmed'},{t:'confirmed'}],
    22:[{t:'confirmed'}],
    23:[{t:'confirmed'},{t:'confirmed'}],
    24:[{t:'confirmed'},{t:'pending'},{t:'cancelled'}],
    25:[{t:'confirmed'},{t:'confirmed'}],
    26:[{t:'confirmed'},{t:'confirmed'},{t:'confirmed'}],
    27:[{t:'confirmed'},{t:'pending'}],
  };
  let html = '';
  for (let i = 0; i < startDay; i++) html += `<div class="month-cell other-month"><span class="month-cell-num">${31-startDay+i+1}</span></div>`;
  for (let d = 1; d <= totalDays; d++) {
    const isToday = d === today;
    const evs = events[d] || [];
    const dots = evs.slice(0,3).map(e => `<div class="month-dot ${e.t}"></div>`).join('');
    html += `<div class="month-cell ${isToday?'today':''} ${evs.length?'has-events':''}" onclick="selectMonthDay(this,${d})">
      <span class="month-cell-num">${d}</span>
      <div class="month-dots">${dots}</div>
    </div>`;
  }
  grid.innerHTML = html;
}
function selectMonthDay(el, day) {
  document.querySelectorAll('#month-grid .month-cell').forEach(c => {
    if (!c.classList.contains('today')) c.style.background = '';
    c.querySelector('.month-cell-num').style.color = '';
  });
  el.style.background = 'rgba(124,58,237,0.12)';
}
buildMonthGrid();
</script>
</body>
</html>
