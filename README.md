<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Nyle Dryer Sizing & Energy ROI Calculator | Niki St.Denis</title>
  <style>
    body {
      background-color: #f1f5f9;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      margin: 0;
      padding: 20px;
    }
    .nyle-calc-container {
      max-width: 800px;
      margin: 20px auto;
      padding: 30px;
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.05);
      color: #1e293b;
    }
    .nyle-profile-header {
      display: flex;
      align-items: center;
      gap: 16px;
      padding-bottom: 20px;
      margin-bottom: 20px;
      border-bottom: 1px solid #e2e8f0;
    }
    .nyle-profile-info h2 {
      margin: 0;
      font-size: 18px;
      color: #0f172a;
    }
    .nyle-profile-info p {
      margin: 2px 0 0 0;
      font-size: 13px;
      color: #64748b;
    }
    .nyle-calc-title {
      font-size: 24px;
      font-weight: 700;
      color: #0f172a;
      margin-top: 0;
      margin-bottom: 8px;
    }
    .nyle-calc-subtitle {
      font-size: 14px;
      color: #64748b;
      margin-bottom: 24px;
    }
    .nyle-calc-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }
    @media (max-width: 768px) {
      .nyle-calc-grid { grid-template-columns: 1fr; }
    }
    .nyle-field-group {
      margin-bottom: 20px;
    }
    .nyle-label-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }
    .nyle-label {
      font-size: 14px;
      font-weight: 600;
      color: #334155;
    }
    .nyle-value-badge {
      font-size: 14px;
      font-weight: 700;
      color: #2563eb;
      background: #eff6ff;
      padding: 2px 8px;
      border-radius: 4px;
    }
    input[type="range"] {
      width: 100%;
      height: 6px;
      border-radius: 3px;
      background: #cbd5e1;
      outline: none;
    }
    .nyle-number-input {
      width: 100%;
      padding: 8px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      font-size: 14px;
      box-sizing: border-box;
    }
    .nyle-results-card {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 8px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .nyle-rec-box {
      background: #1e3a8a;
      color: #ffffff;
      padding: 16px;
      border-radius: 6px;
    }
    .nyle-rec-box small {
      text-transform: uppercase;
      font-size: 11px;
      letter-spacing: 0.5px;
      color: #93c5fd;
    }
    .nyle-rec-box h4 {
      margin: 4px 0 0 0;
      font-size: 18px;
    }
    .nyle-metric-row {
      display: flex;
      justify-content: space-between;
      padding-bottom: 10px;
      border-bottom: 1px dashed #cbd5e1;
      font-size: 14px;
    }
    .nyle-savings-highlight {
      background: #f0fdf4;
      border: 1px solid #bbf7d0;
      padding: 14px;
      border-radius: 6px;
      text-align: center;
    }
    .nyle-savings-highlight strong {
      display: block;
      font-size: 22px;
      color: #16a34a;
    }
    .nyle-cta-btn {
      display: block;
      width: 100%;
      text-align: center;
      background: #2563eb;
      color: white;
      font-weight: 600;
      padding: 12px;
      border-radius: 6px;
      text-decoration: none;
      box-sizing: border-box;
      transition: background 0.2s;
    }
    .nyle-cta-btn:hover {
      background: #1d4ed8;
    }
  </style>
</head>
<body>

<div class="nyle-calc-container" id="calculator-tool">
  <!-- PERSONAL BRAND HEADER -->
  <div class="nyle-profile-header">
    <div class="nyle-profile-info">
      <h2>Niki St.Denis</h2>
      <p>Industrial Drying Specialist | Nyle Systems | nstdenis@nyle.com</p>
    </div>
  </div>

  <div class="nyle-calc-title">Pet Food Batch Sizing & Energy ROI Calculator</div>
  <div class="nyle-calc-subtitle">Adjust your production parameters below to calculate water removal capacity and estimated heat-pump utility savings.</div>

  <div class="nyle-calc-grid">
    <!-- INPUTS COLUMN -->
    <div>
      <div class="nyle-field-group">
        <div class="nyle-label-header">
          <span class="nyle-label">Wet Batch Weight</span>
          <span class="nyle-value-badge" id="weightVal">2,000 lbs</span>
        </div>
        <input type="range" id="batchWeight" min="100" max="10000" step="100" value="2000">
      </div>

      <div class="nyle-field-group">
        <div class="nyle-label-header">
          <span class="nyle-label">Starting Moisture Content</span>
          <span class="nyle-value-badge" id="startMoistVal">70%</span>
        </div>
        <input type="range" id="startMoisture" min="50" max="85" step="1" value="70">
      </div>

      <div class="nyle-field-group">
        <div class="nyle-label-header">
          <span class="nyle-label">Target Moisture Content</span>
          <span class="nyle-value-badge" id="targetMoistVal">10%</span>
        </div>
        <input type="range" id="targetMoisture" min="5" max="25" step="1" value="10">
      </div>

      <div class="nyle-field-group">
        <div class="nyle-label-header">
          <span class="nyle-label">Electricity Rate ($/kWh)</span>
        </div>
        <input type="number" id="elecRate" class="nyle-number-input" value="0.12" step="0.01" min="0.01">
      </div>

      <div class="nyle-field-group">
        <div class="nyle-label-header">
          <span class="nyle-label">Annual Operating Days</span>
        </div>
        <input type="number" id="opDays" class="nyle-number-input" value="250" step="10" min="10">
      </div>
    </div>

    <!-- RESULTS COLUMN -->
    <div class="nyle-results-card">
      <div class="nyle-rec-box">
        <small>Recommended Equipment Class</small>
        <h4 id="recModel">Nyle FD-14 Dehydrator</h4>
      </div>

      <div class="nyle-metric-row">
        <span>Water Removed / Batch:</span>
        <strong id="waterRemoved">1,333 lbs</strong>
      </div>

      <div class="nyle-metric-row">
        <span>Est. Energy (Nyle Heat Pump):</span>
        <strong id="nyleKwh">720 kWh</strong>
      </div>

      <div class="nyle-metric-row">
        <span>Est. Energy (Thermal Hot Air):</span>
        <strong id="tradKwh">1,813 kWh</strong>
      </div>

      <div class="nyle-savings-highlight">
        <span>Est. Annual Cost Savings:</span>
        <strong id="annualSavings">$32,790 / year</strong>
      </div>

      <!-- PERSONAL DIRECT EMAIL TRIGGER BUTTON -->
      <a id="emailCta" href="mailto:nstdenis@nyle.com?subject=Nyle%20Calculator%20Engineering%20Audit%20Request" class="nyle-cta-btn">
        Request Engineering Audit from Niki &rarr;
      </a>
    </div>
  </div>
</div>

<script>
  // Get Elements
  const batchWeight = document.getElementById('batchWeight');
  const startMoisture = document.getElementById('startMoisture');
  const targetMoisture = document.getElementById('targetMoisture');
  const elecRate = document.getElementById('elecRate');
  const opDays = document.getElementById('opDays');

  const weightVal = document.getElementById('weightVal');
  const startMoistVal = document.getElementById('startMoistVal');
  const targetMoistVal = document.getElementById('targetMoistVal');

  const recModel = document.getElementById('recModel');
  const waterRemoved = document.getElementById('waterRemoved');
  const nyleKwh = document.getElementById('nyleKwh');
  const tradKwh = document.getElementById('tradKwh');
  const annualSavings = document.getElementById('annualSavings');
  const emailCta = document.getElementById('emailCta');

  // URL Parameter Pre-filling Logic
  function applyUrlParams() {
    const params = new URLSearchParams(window.location.search);
    if (params.has('batch')) batchWeight.value = params.get('batch');
    if (params.has('start')) startMoisture.value = params.get('start');
    if (params.has('target')) targetMoisture.value = params.get('target');
    if (params.has('rate')) elecRate.value = params.get('rate');
  }

  // Calculation Logic
  function calculate() {
    const W = parseFloat(batchWeight.value);
    const Mi = parseFloat(startMoisture.value) / 100;
    const Mf = parseFloat(targetMoisture.value) / 100;
    const rate = parseFloat(elecRate.value) || 0.12;
    const days = parseFloat(opDays.value) || 250;

    // Update UI Badges
    weightVal.textContent = W.toLocaleString() + ' lbs';
    startMoistVal.textContent = startMoisture.value + '%';
    targetMoistVal.textContent = targetMoisture.value + '%';

    // Formula: Water Removed (lbs) = W * (1 - (1 - Mi) / (1 - Mf))
    const waterLbs = Math.max(0, W * (1 - (1 - Mi) / (1 - Mf)));
    
    // kWh Calculations
    // Nyle Heat Pump ~ 0.54 kWh per lb water
    // Thermal Hot Air ~ 1.36 kWh per lb water
    const nyleEnergy = waterLbs * 0.54;
    const tradEnergy = waterLbs * 1.36;

    const nyleCostPerBatch = nyleEnergy * rate;
    const tradCostPerBatch = tradEnergy * rate;

    const savingsPerBatch = tradCostPerBatch - nyleCostPerBatch;
    const totalAnnualSavings = savingsPerBatch * days;

    // Recommendation Model Logic
    let model = "";
    if (waterLbs < 250) {
      model = "Nyle FD-2.5 Compact Batch Unit";
    } else if (waterLbs < 1500) {
      model = "Nyle FD-14 / FD-24 Chamber Dehydrator";
    } else if (waterLbs < 4000) {
      model = "Nyle Modular Container Food Dryer";
    } else {
      model = "Nyle Multi-Container / Belt Array";
    }

    // Render Output
    recModel.textContent = model;
    waterRemoved.textContent = Math.round(waterLbs).toLocaleString() + ' lbs';
    nyleKwh.textContent = Math.round(nyleEnergy).toLocaleString() + ' kWh';
    tradKwh.textContent = Math.round(tradEnergy).toLocaleString() + ' kWh';
    annualSavings.textContent = '$' + Math.round(totalAnnualSavings).toLocaleString() + ' / year';

    // Dynamic Email Link Update (Pre-populates the prospect's email subject with their results)
    const subject = encodeURIComponent(`Nyle Audit Request: ${W}lbs Batch | ${model}`);
    const body = encodeURIComponent(`Hi Niki,\n\nI ran the numbers on your calculator for our pet food drying line:\n\n- Batch Weight: ${W} lbs\n- Target Model: ${model}\n- Water to Remove: ${Math.round(waterLbs)} lbs/batch\n- Projected Annual Savings: $${Math.round(totalAnnualSavings).toLocaleString()}\n\nI'd like to schedule a quick consultation to discuss equipment specs.\n\nBest,\n[Name]\n[Company]`);
    
    emailCta.href = `mailto:nstdenis@nyle.com?subject=${subject}&body=${body}`;
  }

  // Event Listeners
  [batchWeight, startMoisture, targetMoisture, elecRate, opDays].forEach(input => {
    input.addEventListener('input', calculate);
  });

  // Init
  applyUrlParams();
  calculate();
</script>

</body>
</html>
