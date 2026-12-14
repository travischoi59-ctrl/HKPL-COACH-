<label>主帥名稱</label>
<input id="in-coach-name" value="偉傑／秀英" placeholder="輸入主帥名稱">

<div class="grid2">
  <div>
    <label>起步年齡</label>
    <select id="in-coach-age">
      <option value="30">30 歲（少帥新星・適應快）</option>
      <option value="36" selected>36 歲（黃金當打・平衡型）</option>
      <option value="44">44 歲（資深教頭・聲望高）</option>
    </select>
  </div>
  <div>
    <label>執教風格</label>
    <select id="in-coach-style">
      <option value="進攻壓迫型">進攻壓迫型（入球多、搶攻加成）</option>
      <option value="穩守反擊型">穩守反擊型（對強隊抗衡力強、少失波）</option>
      <option value="青訓培養型">青訓培養型（U22 成長快、預算省）</option>
      <option value="更衣室大師">更衣室大師（士氣高、班主信任高）</option>
    </select>
  </div>
</div>

<label>首間執教港超聯球會（11 隊任揀）</label>
<select id="in-club"></select>
<div id="club-preview-box" style="margin-top:8px;padding:10px;border-radius:10px;background:rgba(2,10,18,0.65);border:1px solid rgba(56,189,248,0.22);font-size:12px;line-height:1.55;color:#cbd5e1;"></div>

<button type="button" id="btn-start-game">✍️ 簽約上任・開記者會！</button>
<button type="button" class="sec hidden" id="btn-continue-save">▶️ 繼續上次執教存檔</button>
