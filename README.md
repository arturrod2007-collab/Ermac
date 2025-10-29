main {
  display: grid;
  grid-template-columns: 1fr 340px;
  gap: 20px;
  margin-top: 22px;
}
.card {
  background: var(--card);
  border-radius: 14px;
  padding: 18px;
  box-shadow: 0 8px 30px rgba(2,6,12,0.6);
  border: 1px solid rgba(255,255,255,0.02);
}
.lore h2 { margin-top: 0; }
.lore p { line-height: 1.5; color: #dfe9f6; }
.stats {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
  margin-top: 12px;
}
.stat {
  background: var(--glass);
  padding: 12px;
  border-radius: 10px;
}
.stat strong { display: block; font-size: 18px; }
.stat small { color: var(--muted); }
.power-bar {
  height: 18px;
  background: rgba(255,255,255,0.06);
  border-radius: 9px;
  overflow: hidden;
  margin-top: 10px;
}
.power-level {
  height: 100%;
  width: 80%;
  background: linear-gradient(90deg, var(--accent), #f04f4f);
  transition: width .5s ease;
}
.right .portrait {
  height: 220px;
  border-radius: 10px;
  background: linear-gradient(180deg,#1a1f26,#0f1114);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  color: var(--muted);
  border: 1px solid rgba(255,255,255,0.02);
}
.right .info { margin-top: 14px; }
.tag {
  display: inline-block;
  padding: 6px 10px;
  border-radius: 999px;
  background: rgba(255,255,255,0.03);
  font-size: 13px;
}
.souls {
  margin-top: 12px;
  display: flex;
  align-items: center;
  gap: 8px;
}
.souls button {
  background: transparent;
  border: 1px solid rgba(255,255,255,0.06);
  padding: 8px 10px;
  border-radius: 8px;
  color: inherit;
  cursor: pointer;
}
footer {
  margin-top: 26px;
  text-align: center;
  color: var(--muted);
  font-size: 13px;
}
@media (max-width: 880px) {
  main { grid-template-columns: 1fr; }
  .right { order: -1; }
}
