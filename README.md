<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
  <title>Swiftlet Farm Management System</title>  
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">  
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/flatpickr/dist/flatpickr.min.css">  
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">  
  <style>  
    :root {  
      --bg: #f8fafc;  
      --card: #ffffff;  
      --primary: #4f46e5;  
      --primary-light: #818cf8;  
      --primary-dark: #3730a3;  
      --success: #10b981;  
      --success-light: #34d399;  
      --warning: #f59e0b;  
      --warning-light: #fbbf24;  
      --danger: #ef4444;  
      --danger-light: #f87171;  
      --text: #1e293b;  
      --muted: #64748b;  
      --border: #e2e8f0;  
      --border-light: #f1f5f9;  
      --shadow: 0 10px 25px rgba(0,0,0,0.08);  
      --shadow-light: 0 4px 12px rgba(0,0,0,0.05);  
      --radius: 20px;  
      --radius-sm: 12px;  
      --radius-lg: 24px;  
    }  
  
    * {  
      margin: 0;  
      padding: 0;  
      box-sizing: border-box;  
      font-family: 'Inter', sans-serif;  
    }  
  
    body {  
      background: linear-gradient(135deg, #f0f4ff 0%, #e6f7ff 100%);  
      color: var(--text);  
      font-size: 16px;  
      line-height: 1.5;  
      min-height: 100vh;  
      display: flex;  
      align-items: center;  
      justify-content: center;
      padding: 8px;
    }  
  
    /* 自适应高度容器 */
    .app-container {
      width: 100%;
      max-width: 480px;
      height: calc(100vh - 16px); /* 减去body的padding */
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }
  
    .app {  
      width: 100%;
      height: 100%;
      background: var(--card);  
      border-radius: var(--radius-lg);  
      overflow: hidden;  
      box-shadow: var(--shadow);  
      transition: transform 0.3s ease;  
      border: 1px solid var(--border-light);  
      display: flex;
      flex-direction: column;
    }  
  
    header {  
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));  
      color: white;  
      padding: 16px 24px;  
      text-align: center;  
      position: relative;  
      overflow: hidden;  
      flex-shrink: 0;
    }  
  
    header::before {  
      content: '';  
      position: absolute;  
      top: -50%;  
      left: -50%;  
      width: 200%;  
      height: 200%;  
      background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);  
    }  
  
    header h1 {  
      font-size: 18px;  
      font-weight: 700;  
      margin: 0;  
      letter-spacing: -0.3px;  
      position: relative;  
    }  
  
    .form-container {  
      padding: 12px 24px;  
      background: var(--bg);  
      border-bottom: 1px solid var(--border-light);  
      flex-shrink: 0;
    }  
  
    .form {  
      display: grid;  
      grid-template-columns: auto 1fr 1fr 1fr;  
      gap: 8px;  
      align-items: center;  
    }  
  
    .form-label {  
      font-weight: 600;  
      font-size: 14px;  
      color: var(--text);  
      white-space: nowrap;  
      padding: 0 8px;  
    }  
  
    select, input {  
      padding: 10px 8px;  
      border: 1.5px solid var(--border);  
      border-radius: var(--radius-sm);  
      background: white;  
      font-size: 14px;  
      transition: all 0.3s;  
      box-shadow: var(--shadow-light);  
      font-weight: 500;  
      text-align: center;  
      width: 100%;  
      min-height: 45px; /* 稍微减小高度 */
      display: flex;
      align-items: center;
      justify-content: center;
    }  
  
    /* 类型选择框宽度较小 */
    #type {
      min-width: 60px;
    }

    /* 日期框高度与其他选择框保持一致 */
    #date {
      min-height: 45px;
    }
  
    select {  
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 24 24' stroke='%234f46e5'%3E%3Cpath stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M19 9l-7 7-7-7'%3E%3C/path%3E%3C/svg%3E");  
      background-repeat: no-repeat;  
      background-position: right 8px center;  
      background-size: 14px;  
      appearance: none;  
      font-weight: 600;  
      color: var(--primary);  
    }  
  
    select:focus, input:focus {  
      outline: none;  
      border-color: var(--primary);  
      box-shadow: 0 0 0 3px rgba(79,70,229,0.15);  
      transform: translateY(-2px);  
    }  
  
    .controls {  
      padding: 8px 24px; /* 减少上下内边距 */
      background: var(--bg);  
      border-bottom: 1px solid var(--border-light);  
      flex-shrink: 0;
    }  
  
    .btns {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 8px;  
    }  
  
    .control-btn {  
      padding: 14px 6px;  
      border: none;  
      border-radius: var(--radius-sm);  
      color: white;  
      font-weight: 600;  
      font-size: 14px;  
      cursor: pointer;  
      transition: all 0.3s;  
      box-shadow: var(--shadow-light);  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      justify-content: center;  
      gap: 5px;  
      min-height: 65px; /* 稍微减小高度 */
    }  
  
    .control-btn i {  
      font-size: 18px;  
      opacity: 0.9;  
    }  
  
    .control-btn:hover {  
      transform: translateY(-2px);  
      box-shadow: 0 4px 15px rgba(0,0,0,0.15);  
    }  
  
    .hist {   
      background: linear-gradient(135deg, var(--warning), #d97706);  
    }  
    .clear {   
      background: linear-gradient(135deg, var(--danger), #dc2626);  
    }  
  
    .save-notice {  
      text-align: center;  
      padding: 8px;  
      background: linear-gradient(135deg, #fef3c7, #fde68a);  
      color: #92400e;  
      font-size: 12px;  
      font-weight: 600;  
      border-radius: var(--radius-sm);  
      margin: 0 24px 8px; /* 减少底部外边距 */
      animation: fadeIn 0.5s;  
      display: none;  
      border-left: 4px solid var(--warning);  
      box-shadow: var(--shadow-light);  
      flex-shrink: 0;
    }  
  
    .floor-tabs {  
      display: flex;  
      gap: 8px;  
      padding: 8px 24px; /* 减少上下内边距 */
      background: var(--bg);  
      flex-shrink: 0;
    }  
  
    .tab {  
      flex: 1;  
      padding: 14px 10px;  
      text-align: center;  
      background: white;  
      border: 1.5px solid var(--border);  
      border-radius: var(--radius-sm);  
      font-weight: 600;  
      transition: all 0.3s;  
      cursor: pointer;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      gap: 6px;  
      font-size: 14px;  
      box-shadow: var(--shadow-light);  
      min-height: 65px; /* 稍微减小高度 */
    }  
  
    .tab i {  
      font-size: 16px;  
    }  
  
    .tab.active {  
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));  
      color: white;  
      border: none;  
      box-shadow: 0 4px 15px rgba(79,70,229,0.25);  
      transform: translateY(-2px);  
    }  
  
    .grid-container {  
      flex: 1;
      overflow-y: auto;  
      padding: 0 24px;  
      scrollbar-width: thin;  
    }  
  
    .grid {  
      display: flex;  
      flex-direction: column;  
      gap: 6px; /* 减少间距 */
      padding: 12px 0; /* 减少内边距 */
    }  
  
    .row {  
      display: flex;  
      gap: 6px; /* 减少间距 */
      animation: fadeIn 0.3s ease;  
    }  
  
    @keyframes fadeIn {  
      from { opacity: 0; transform: translateY(10px); }  
      to { opacity: 1; transform: none; }  
    }  
  
    .cell {  
      flex: 1;  
      background: var(--card);  
      border: 1.5px solid var(--border);  
      border-radius: var(--radius-sm);  
      padding: 10px 6px; /* 减少内边距 */
      text-align: center;  
      cursor: pointer;  
      position: relative;  
      transition: all 0.3s;  
      box-shadow: var(--shadow-light);  
      min-height: 60px; /* 减小高度 */
      display: flex;  
      flex-direction: column;  
      justify-content: center;  
    }  
  
    .cell:hover {  
      transform: translateY(-3px);  
      box-shadow: 0 6px 20px rgba(0,0,0,0.12);  
      border-color: var(--primary-light);  
    }  
  
    .cell.low {   
      background: linear-gradient(135deg, #dbeafe, #e0f2fe);  
      border-color: #93c5fd;   
    }  
      
    .cell.mid {   
      background: linear-gradient(135deg, #bfdbfe, #dbeafe);  
      border-color: #60a5fa;   
    }  
      
    .cell.high {   
      background: linear-gradient(135deg, #93c5fd, #bfdbfe);  
      border-color: #3b82f6;   
    }  
  
    .no {  
      font-weight: 700;  
      font-size: 13px; /* 减小字体 */
      color: var(--primary);  
      margin-bottom: 3px; /* 减少间距 */
    }  
  
    .badge {  
      position: absolute;  
      top: 5px;  
      right: 5px;  
      background: var(--primary);  
      color: white;  
      padding: 2px 5px;  
      border-radius: 6px;  
      font-size: 9px; /* 减小字体 */
      font-weight: 700;  
      box-shadow: 0 2px 6px rgba(79,70,229,0.3);  
    }  
  
    .chips {  
      display: flex;  
      gap: 2px; /* 减少间距 */
      margin-top: 3px; /* 减少间距 */
      flex-wrap: wrap;  
      justify-content: center;  
    }  
  
    .chip {  
      padding: 2px 4px;  
      border-radius: 5px;  
      font-size: 9px; /* 减小字体 */
      font-weight: 700;  
      background: rgba(255,255,255,0.95);  
      border: 1px solid var(--border);  
      backdrop-filter: blur(10px);  
      min-width: 25px; /* 减小宽度 */
    }  
  
    .chip.s {   
      color: var(--success);  
      background: rgba(16,185,129,0.15);  
      border-color: rgba(16,185,129,0.3);  
    }  
    .chip.b {   
      color: var(--warning);  
      background: rgba(245,158,11,0.15);  
      border-color: rgba(245,158,11,0.3);  
    }  
    .chip.h {   
      color: #d946ef;  
      background: rgba(217,70,239,0.15);  
      border-color: rgba(217,70,239,0.3);  
    }  
  
    .summary {  
      display: grid;  
      grid-template-columns: repeat(4, 1fr);  
      gap: 8px;  
      padding: 12px 24px; /* 减少内边距 */
      background: var(--bg);  
      flex-shrink: 0;
    }  
  
    .sum {  
      background: white;  
      padding: 6px 4px; /* 减少内边距 */
      border-radius: var(--radius-sm);  
      text-align: center;  
      border: 1.5px solid var(--border);  
      box-shadow: var(--shadow-light);  
      transition: all 0.3s;  
      display: flex;  
      flex-direction: column;  
      justify-content: center;  
      align-items: center;
      min-height: 55px; /* 减小高度 */
      aspect-ratio: 5 / 4; /* 宽:高 = 5:4 */
    }  
  
    .sum:hover {  
      transform: translateY(-2px);  
      box-shadow: 0 4px 15px rgba(0,0,0,0.1);  
    }  
  
    /* Small 格子样式 */
    .sum.small {  
      background: linear-gradient(135deg, #d1fae5, #a7f3d0);  
      border-color: #34d399;  
    }  
  
    /* Big 格子样式 */
    .sum.big {  
      background: linear-gradient(135deg, #fef3c7, #fde68a);  
      border-color: #f59e0b;  
    }  
  
    /* Harvest 格子样式 */
    .sum.harvest {  
      background: linear-gradient(135deg, #fae8ff, #f3e8ff);  
      border-color: #d946ef;  
    }  
  
    /* Weight 格子样式 */
    .sum.weight {  
      background: linear-gradient(135deg, #e0e7ff, #c7d2fe);  
      border-color: #818cf8;  
    }  
  
    .sum strong {  
      font-size: 15px; /* 减小字体 */
      font-weight: 700;  
      color: var(--primary);  
      display: block;  
      margin-top: 2px;  
    }  
  
    /* Small 格子的数字颜色 */
    .sum.small strong {  
      color: #065f46;  
    }  
  
    /* Big 格子的数字颜色 */
    .sum.big strong {  
      color: #92400e;  
    }  
  
    /* Harvest 格子的数字颜色 */
    .sum.harvest strong {  
      color: #86198f;  
    }  
  
    /* Weight 格子的数字颜色 */
    .sum.weight strong {  
      color: #3730a3;  
    }  
  
    /* 调整所有格子标题为粗体 */
    .sum > div:first-child {
      font-weight: 700;
      font-size: 13px; /* 减小字体 */
    }

    .weight-input {  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      gap: 0px; /* 减少间距 */
      width: 100%;
      height: 100%;
      justify-content: center;
    }  
  
    .weight-input-container {  
      display: flex;  
      gap: 4px;  
      align-items: center;  
      justify-content: center;  
      width: 100%;
      margin-top: 0px; /* 进一步减少与标题的距离 */
    }  
  
    .weight-input input {  
      width: 65px; /* 减小宽度 */
      padding: 5px;  
      border: 1.5px solid var(--border);  
      border-radius: var(--radius-sm);  
      font-size: 13px; /* 减小字体 */
      font-weight: 600;  
      text-align: center;  
      background: white;  
      -moz-appearance: textfield;  
      aspect-ratio: 5 / 3; /* 宽:高 = 5:3 */
      min-height: 38px; /* 减小高度 */
    }  
  
    .weight-input input::-webkit-outer-spin-button,  
    .weight-input input::-webkit-inner-spin-button {  
      -webkit-appearance: none;  
      margin: 0;  
    }  
  
    .weight-input input:focus {  
      outline: none;  
      border-color: var(--primary);  
      box-shadow: 0 0 0 2px rgba(79,70,229,0.15);  
    }  
  
    .weight-unit {  
      font-weight: 700; /* 改为粗体 */
      color: #000000; /* 改为黑色 */
      font-size: 11px; /* 调小单位字体 */
    }  
  
    .action-buttons {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 8px;  
      padding: 12px 24px; /* 减少内边距 */
      background: var(--bg);  
      flex-shrink: 0;
    }  
  
    .save-btn {  
      padding: 16px;  
      background: linear-gradient(135deg, var(--primary), var(--primary-dark));  
      color: white;  
      border: none;  
      border-radius: var(--radius-sm);  
      font-size: 14px; /* 减小字体 */
      font-weight: 600;  
      box-shadow: 0 4px 15px rgba(79,70,229,0.3);  
      transition: all 0.3s;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      gap: 8px;  
      cursor: pointer;  
      min-height: 65px; /* 减小高度 */
    }  
  
    .save-btn:hover {  
      transform: translateY(-2px);  
      box-shadow: 0 6px 20px rgba(79,70,229,0.4);  
    }  
  
    .print-btn {  
      padding: 16px;  
      background: linear-gradient(135deg, var(--success), #059669);  
      color: white;  
      border: none;  
      border-radius: var(--radius-sm);  
      font-size: 14px; /* 减小字体 */
      font-weight: 600;  
      box-shadow: 0 4px 15px rgba(16,185,129,0.3);  
      transition: all 0.3s;  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      gap: 8px;  
      cursor: pointer;  
      min-height: 65px; /* 减小高度 */
    }  
  
    .print-btn:hover {  
      transform: translateY(-2px);  
      box-shadow: 0 6px 20px rgba(16,185,129,0.4);  
    }  

    /* 底部版权信息 */
    .footer {
      text-align: center;
      padding: 10px 24px; /* 减少内边距 */
      background: var(--bg);
      color: var(--muted);
      font-size: 11px; /* 减小字体 */
      font-weight: 500;
      border-top: 1px solid var(--border-light);
      flex-shrink: 0;
    }
  
    .modal {  
      position: fixed;  
      inset: 0;  
      background: rgba(0,0,0,0.5);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      padding: 14px;  
      z-index: 999;  
      backdrop-filter: blur(8px);  
    }  
  
    .box {  
      background: white;  
      border-radius: var(--radius);  
      padding: 22px;  
      width: 100%;  
      max-width: 360px;  
      box-shadow: 0 25px 60px rgba(0,0,0,0.25);  
      animation: popIn 0.3s ease;  
      border: 1px solid var(--border-light);  
    }  
  
    @keyframes popIn {  
      from { opacity: 0; transform: scale(0.9) translateY(20px); }  
      to { opacity: 1; transform: scale(1) translateY(0); }  
    }  
  
    .ctrl {  
      display: flex;  
      gap: 8px;  
      align-items: center;  
      margin: 14px 0;  
    }  
  
    .modal-btn {  
      padding: 12px 16px;  
      border: none;  
      border-radius: var(--radius-sm);  
      font-weight: 600;  
      font-size: 13px;  
      cursor: pointer;  
      transition: all 0.3s;  
      box-shadow: var(--shadow-light);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      gap: 6px;  
      min-width: 70px;  
    }  
  
    .modal-btn:hover {  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(0,0,0,0.15);  
    }  
  
    .modal-btn.ok {   
      background: linear-gradient(135deg, var(--success), #059669);  
      color: white;  
    }  
    .modal-btn.clear {   
      background: linear-gradient(135deg, var(--danger), #dc2626);  
      color: white;  
    }  
    .modal-btn.cancel {   
      background: linear-gradient(135deg, #3b82f6, #1d4ed8);  
      color: white;  
    }  
  
    /* 统一的无边框弹窗按钮样式 */  
    .modal-control-btn {  
      flex: 1;  
      padding: 14px;  
      border: none;  
      border-radius: var(--radius-sm);  
      font-size: 18px;  
      font-weight: 700;  
      transition: all 0.3s;  
      cursor: pointer;  
      box-shadow: var(--shadow-light);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
    }  
  
    /* Small 类型的按钮 - 无边框 */  
    .ctrl.small .modal-control-btn.minus {  
      background: linear-gradient(135deg, var(--success-light), var(--success));  
      color: white;  
    }  
  
    .ctrl.small .modal-control-btn.plus {  
      background: linear-gradient(135deg, var(--success-light), var(--success));  
      color: white;  
    }  
  
    .ctrl.small .modal-control-btn.minus:hover {  
      background: linear-gradient(135deg, var(--success), #059669);  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(16,185,129,0.3);  
    }  
  
    .ctrl.small .modal-control-btn.plus:hover {  
      background: linear-gradient(135deg, var(--success), #059669);  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(16,185,129,0.3);  
    }  
  
    /* Big 类型的按钮 - 无边框 */  
    .ctrl.big .modal-control-btn.minus {  
      background: linear-gradient(135deg, var(--warning-light), var(--warning));  
      color: white;  
    }  
  
    .ctrl.big .modal-control-btn.plus {  
      background: linear-gradient(135deg, var(--warning-light), var(--warning));  
      color: white;  
    }  
  
    .ctrl.big .modal-control-btn.minus:hover {  
      background: linear-gradient(135deg, var(--warning), #d97706);  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(245,158,11,0.3);  
    }  
  
    .ctrl.big .modal-control-btn.plus:hover {  
      background: linear-gradient(135deg, var(--warning), #d97706);  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(245,158,11,0.3);  
    }  
  
    /* Harvest 类型的按钮 - 无边框 */  
    .ctrl.harvest .modal-control-btn.minus {  
      background: linear-gradient(135deg, #f0abfc, #d946ef);  
      color: white;  
    }  
  
    .ctrl.harvest .modal-control-btn.plus {  
      background: linear-gradient(135deg, #f0abfc, #d946ef);  
      color: white;  
    }  
  
    .ctrl.harvest .modal-control-btn.minus:hover {  
      background: linear-gradient(135deg, #d946ef, #c026d3);  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(217,70,239,0.3);  
    }  
  
    .ctrl.harvest .modal-control-btn.plus:hover {  
      background: linear-gradient(135deg, #d946ef, #c026d3);  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(217,70,239,0.3);  
    }  
  
    /* 数字显示框 */  
    .num {  
      min-width: 60px;  
      text-align: center;  
      font-size: 22px;  
      font-weight: 700;  
      padding: 10px;  
      border-radius: var(--radius-sm);  
      border: 1.5px solid var(--border);  
      box-shadow: var(--shadow-light);  
      background: white;  
      color: var(--text);  
    }  
  
    /* 标签样式 */  
    .ctrl-label {   
      text-align: center;   
      font-weight: 600;   
      margin-bottom: 6px;   
      font-size: 14px;  
      color: var(--text);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      gap: 8px;  
    }  
  
    .ctrl-label::before {  
      content: '';  
      width: 12px;  
      height: 12px;  
      border-radius: 50%;  
    }  
  
    .ctrl-label.small::before {  
      background: var(--success);  
    }  
  
    .ctrl-label.big::before {  
      background: var(--warning);  
    }  
  
    .ctrl-label.harvest::before {  
      background: #d946ef;  
    }  
  
    input, textarea {  
      width: 100%;  
      padding: 10px;  
      border: 1.5px solid var(--border);  
      border-radius: var(--radius-sm);  
      margin-top: 8px;  
      font-size: 13px;  
      transition: all 0.3s;  
      background: white;  
      box-shadow: var(--shadow-light);  
    }  
  
    input:focus, textarea:focus {  
      outline: none;  
      border-color: var(--primary);  
      box-shadow: 0 0 0 3px rgba(79,70,229,0.15);  
    }  
  
    .acts {  
      display: grid;  
      grid-template-columns: 1fr 1fr 1fr;  
      gap: 8px;  
      margin-top: 18px;  
    }  
  
    .load-btn {   
      background: linear-gradient(135deg, var(--success), #059669);  
      color: white;   
      padding: 8px 12px;   
      border: none;   
      border-radius: var(--radius-sm);   
      font-size: 12px;   
      cursor: pointer;   
      transition: all 0.3s;  
      font-weight: 600;  
      box-shadow: var(--shadow-light);  
      display: flex;  
      align-items: center;  
      gap: 5px;  
    }  
      
    .load-btn:hover {  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(16,185,129,0.3);  
    }  
  
    .close-btn {   
      background: linear-gradient(135deg, var(--danger), #dc2626);  
      color: white;   
      padding: 12px;   
      border: none;   
      border-radius: var(--radius-sm);   
      font-size: 14px;   
      cursor: pointer;   
      width: 100%;   
      margin-top: 10px;   
      transition: all 0.3s;  
      font-weight: 600;  
      box-shadow: var(--shadow-light);  
      display: flex;  
      align-items: center;  
      justify-content: center;  
      gap: 6px;  
    }  
      
    .close-btn:hover {  
      transform: translateY(-2px);  
      box-shadow: 0 4px 12px rgba(239,68,68,0.3);  
    }  
  
    .history-search {  
      margin-bottom: 14px;  
    }  
  
    .history-list {  
      list-style: none;  
      padding: 0;  
      max-height: 260px;  
      overflow-y: auto;  
    }  
  
    .history-item {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      padding: 12px;  
      margin: 6px 0;  
      background: var(--bg);  
      border-radius: var(--radius-sm);  
      transition: all 0.3s;  
      border: 1.5px solid var(--border);  
      box-shadow: var(--shadow-light);  
    }  
  
    .history-item:hover {  
      background: white;  
      transform: translateX(4px);  
      box-shadow: 0 6px 18px rgba(0,0,0,0.12);  
    }  
  
    @media (max-width: 480px) {  
      body {  
        padding: 6px;  
      }  
        
      .app-container {
        height: calc(100vh - 12px); /* 调整高度 */
      }
        
      .app {  
        border-radius: 16px;  
      }  
        
      header {  
        padding: 14px 20px;  
      }  
        
      .form-container,  
      .controls,  
      .floor-tabs,  
      .action-buttons {  
        padding-left: 20px;  
        padding-right: 20px;  
      }  
        
      .grid-container {  
        padding: 0 20px;  
      }  
        
      .summary {  
        padding: 10px 20px;  
        gap: 6px;  
      }  
        
      .cell {  
        padding: 8px 4px;  
        min-height: 55px;  
      }  
        
      .sum {  
        padding: 5px 3px;  
        min-height: 50px;  
      }  
        
      .sum strong {  
        font-size: 13px;  
      }  
        
      .weight-input input {  
        width: 55px;  
        font-size: 12px;  
        min-height: 32px;  
      }  
        
      .weight-unit {  
        font-size: 10px;  
      }  
        
      .control-btn {  
        min-height: 60px;  
        font-size: 13px;  
        padding: 12px 6px;  
      }  
        
      .control-btn i {  
        font-size: 16px;  
      }  
        
      .tab {  
        min-height: 60px;  
        padding: 12px 10px;  
        font-size: 13px;  
      }  
        
      .save-btn, .print-btn {  
        min-height: 60px;  
        padding: 14px;  
        font-size: 13px;  
      }  
        
      .modal-btn {  
        padding: 8px 10px;  
        font-size: 12px;  
      }  
        
      .modal-control-btn {  
        padding: 12px;  
        font-size: 16px;  
      }  
        
      .num {  
        min-width: 55px;  
        font-size: 20px;  
        padding: 8px;  
      }  
        
      .flatpickr-calendar {  
        position: fixed !important;  
        top: 50% !important;  
        left: 50% !important;  
        transform: translate(-50%, -50%) !important;  
        width: 90% !important;  
        max-width: 280px !important;  
      }  
    }  
  
    @media (max-width: 360px) {  
      .form {  
        grid-template-columns: 1fr;  
        gap: 6px;  
      }  
        
      .form-label {  
        display: none;  
      }  
        
      .summary {  
        grid-template-columns: repeat(2, 1fr);  
      }  
        
      .cell {  
        min-height: 50px;  
        padding: 6px 3px;  
      }  
        
      .no {  
        font-size: 11px;  
      }  
        
      .chip {  
        font-size: 8px;  
        padding: 1px 3px;  
        min-width: 22px;  
      }  
        
      .acts {  
        grid-template-columns: 1fr;  
        gap: 6px;  
      }  
        
      .control-btn, .tab, .save-btn, .print-btn {  
        min-height: 55px;  
      }  
        
      .weight-input input {  
        width: 50px;  
        font-size: 11px;  
        min-height: 30px;  
      }  
    }  
  
    @media (min-width: 768px) {  
      body {  
        padding: 16px;  
      }  
        
      .app-container {
        max-width: 480px;
        height: calc(100vh - 32px);
      }
    }  
  </style>  
</head>  
<body>  
  
<div class="app-container">
  <div class="app">  
    <header>  
      <h1>Growth of Bird's Nest & Harvest Report</h1>  
    </header>  
  
    <div class="form-container">  
      <div class="form">  
        <div class="form-label">SFH No.</div>  
        <select id="type">  
          <option value="S">S</option>  
          <option value="E">E</option>  
          <option value="L">L</option>  
          <option value="C">C</option>  
        </select>  
        <select id="no"></select>  
        <input type="text" id="date" placeholder="Select Date">  
      </div>  
    </div>  
  
    <div class="controls">  
      <div class="btns">  
        <button class="control-btn hist" id="hist"><i class="fas fa-history"></i> History</button>  
        <button class="control-btn clear" id="clearAll"><i class="fas fa-trash"></i> Clear</button>  
      </div>  
    </div>  
  
    <div class="save-notice" id="saveNotice">  
      <i class="fas fa-check-circle"></i> Data saved locally — use same device/browser for History  
    </div>  
  
    <div class="floor-tabs">  
      <div class="tab active" data-f="1">  
        <i class="fas fa-building"></i> 1st Floor  
      </div>  
      <div class="tab" data-f="2">  
        <i class="fas fa-building"></i> 2nd Floor  
      </div>  
    </div>  
  
    <div class="grid-container">  
      <div class="grid" id="grid"></div>  
    </div>  
  
    <div class="summary">  
      <div class="sum small">Small<br><strong id="s">0</strong></div>  
      <div class="sum big">Big<br><strong id="b">0</strong></div>  
      <div class="sum harvest">Harvest<br><strong id="h">0</strong></div>  
      <div class="sum weight weight-input">  
        <div>Weight</div>  
        <div class="weight-input-container">  
          <input type="number" id="totalWeight" placeholder="0" min="0" step="0.1">  
          <span class="weight-unit">g</span>  
        </div>  
      </div>  
    </div>  
  
    <div class="action-buttons">  
      <button class="save-btn" id="save">  
        <i class="fas fa-save"></i> Save  
      </button>  
      <button class="print-btn" onclick="openPrint()">  
        <i class="fas fa-print"></i> Generate Report  
      </button>  
    </div>

    <div class="footer">
      Generated by Swiftlet Farm Management System
    </div>
  </div>  
</div>
  
<div id="modal" style="display:none"></div>  
  
<script src="https://cdn.jsdelivr.net/npm/flatpickr"></script>  
  
<script>  
// 40 Rows  
const ROWS = 40, SIDES = ['L','R'];  
let floor = '1';  
  
const noEl = document.getElementById('no');  
for(let i=1;i<=100;i++) noEl.innerHTML += `<option>${String(i).padStart(3,'0')}</option>`;  
noEl.value = '001';  
  
const key = () => `${document.getElementById('type').value}${noEl.value}_${document.getElementById('date').value}`;  
  
const load = () => JSON.parse(localStorage.getItem('SWIFTLET_PRO')||'{}');  
const save = o => localStorage.setItem('SWIFTLET_PRO', JSON.stringify(o));  
  
function show() {  
  const k = key(), data = load()[k] || {f:{'1':{},'2':{}}, weight: 0};  
  const g = document.getElementById('grid'); g.innerHTML = '';  
    
  document.getElementById('totalWeight').value = data.weight || 0;  
    
  for(let r=1;r<=ROWS;r++){  
    const row = document.createElement('div'); row.className='row';  
    SIDES.forEach(s=>{  
      const id = r+s, rec = data.f[floor][id] || {s:0,b:0,h:0,r:''};  
      const tot = rec.s + rec.b + rec.h;  
      const cell = document.createElement('div');  
      cell.className = `cell ${tot==0?'':tot<=2?'low':tot<=5?'mid':'high'}`;  
      cell.innerHTML = `<div class="no">${id}</div><div class="badge">${tot}</div>  
        <div class="chips">  
          <div class="chip s">S:${rec.s}</div>  
          <div class="chip b">B:${rec.b}</div>  
          <div class="chip h">H:${rec.h}</div>  
        </div>`;  
      cell.onclick = () => edit(id, rec);  
      row.appendChild(cell);  
    });  
    g.appendChild(row);  
  }  
  sumAll();  
}  
  
function sumAll() {  
  const k = key(), data = load()[k] || {f:{'1':{},'2':{}}};  
  let s=0, b=0, h=0;  
  ['1','2'].forEach(f => {  
    Object.values(data.f[f]||{}).forEach(r => {  
      s += r.s||0; b += r.b||0; h += r.h||0;  
    });  
  });  
  document.getElementById('s').innerText = s;  
  document.getElementById('b').innerText = b;  
  document.getElementById('h').innerText = h;  
}  
  
// Print Function  
function openPrint() {  
  const k = key(), data = load()[k] || {f:{'1':{},'2':{}}, weight: 0};  
  const type = document.getElementById('type').value;  
  const no = noEl.value;  
  const date = document.getElementById('date').value;  
  const weight = data.weight || 0;  
  
  let html = `  
  <!DOCTYPE html>  
  <html><head><meta charset="UTF-8"><title>${type}${no} @ ${date}</title>  
  <style>  
    @page { size: A4; margin: 8mm; }  
    body {   
      font-family: Arial, Helvetica, sans-serif;   
      margin: 0;   
      color: #000;   
      line-height: 1;   
      font-size: 7px;  
      -webkit-print-color-adjust: exact;  
    }  
    .header {   
      text-align: center;   
      margin-bottom: 6px;   
      padding-bottom: 3px;   
      border-bottom: 2px solid #4f46e5;   
    }  
    .header h1 {   
      font-size: 12px;   
      color: #4f46e5;   
      margin: 0;   
      font-weight: 700;   
    }  
    .header p {   
      font-size: 8px;   
      color: #555;   
      margin: 1px 0 0;   
    }  
    .floors-container {  
      display: flex;  
      gap: 4px;  
      margin-bottom: 6px;  
    }  
    .floor-section {  
      flex: 1;  
    }  
    h2 {   
      color: #4f46e5;   
      margin: 4px 0 2px;   
      font-size: 9px;   
      border-bottom: 1px solid #eef2ff;   
      padding-bottom: 1px;   
    }  
    table {   
      width: 100%;   
      border-collapse: collapse;   
      font-size: 6px;   
    }  
    th, td {   
      border: 1px solid #ccc;   
      padding: 1px;   
      text-align: center;   
      height: 10px;  
    }  
    th {   
      background: #4f46e5;   
      color: white;   
      font-weight: 600;   
      font-size: 6px;  
      padding: 2px 1px;  
    }  
    .row-col {  
      width: 20px;  
    }  
    .num-col {  
      width: 15px;  
    }  
    .remark-col {  
      width: 25px;  
    }  
    .subtotal th {   
      background: #10b981;   
      color: white;   
    }  
    .total-section {  
      margin-top: 6px;  
      border-top: 2px solid #4f46e5;  
      padding-top: 3px;  
    }  
    .total-table {  
      width: 100%;  
      border-collapse: collapse;  
    }  
    .total th {   
      background: #1e40af;   
      color: white;   
      font-size: 8px;  
      padding: 3px;  
    }  
    .total td {   
      font-weight: 700;   
      font-size: 9px;   
      padding: 3px;  
    }  
    .footer {   
      text-align: center;   
      margin-top: 8px;   
      color: #888;   
      font-size: 7px;   
    }  
    @media print {   
      body { margin: 0; }  
    }  
  </style>  
  </head><body>  
  <div class="header">  
    <h1>Swiftlet Harvest Report</h1>  
    <p><strong>SFH No.:</strong> ${type}${no} &nbsp;|&nbsp; <strong>Date:</strong> ${date}</p>  
  </div>  
    
  <div class="floors-container">`;  
  
  // --- 1st Floor (Left Side) ---  
  html += `<div class="floor-section">  
    <h2>1st Floor</h2>  
    <table>  
      <tr>  
        <th class="row-col" rowspan="2">Row</th>  
        <th colspan="4">Left (L)</th>  
        <th colspan="4">Right (R)</th>  
      </tr>  
      <tr>  
        <th class="num-col">S</th><th class="num-col">B</th><th class="num-col">H</th><th class="remark-col">Remark</th>  
        <th class="num-col">S</th><th class="num-col">B</th><th class="num-col">H</th><th class="remark-col">Remark</th>  
      </tr>`;  
  
  let f1LeftS = 0, f1LeftB = 0, f1LeftH = 0;  
  let f1RightS = 0, f1RightB = 0, f1RightH = 0;  
    
  for(let r=1; r<=ROWS; r++){  
    const left = data.f['1'][r+'L'] || {s:0,b:0,h:0,r:''};  
    const right = data.f['1'][r+'R'] || {s:0,b:0,h:0,r:''};  
      
    f1LeftS += left.s;  
    f1LeftB += left.b;  
    f1LeftH += left.h;  
      
    f1RightS += right.s;  
    f1RightB += right.b;  
    f1RightH += right.h;  
  
    html += `<tr>  
      <td class="row-col"><strong>${r}</strong></td>  
      <td class="num-col">${left.s}</td><td class="num-col">${left.b}</td><td class="num-col">${left.h}</td><td class="remark-col">${left.r}</td>  
      <td class="num-col">${right.s}</td><td class="num-col">${right.b}</td><td class="num-col">${right.h}</td><td class="remark-col">${right.r}</td>  
    </tr>`;  
  }  
    
  const f1TotalS = f1LeftS + f1RightS;  
  const f1TotalB = f1LeftB + f1RightB;  
  const f1TotalH = f1LeftH + f1RightH;  
    
  html += `<tr class="subtotal">  
    <th class="row-col" colspan="1">1st Floor Total</th>  
    <th class="num-col">${f1LeftS}</th><th class="num-col">${f1LeftB}</th><th class="num-col">${f1LeftH}</th><th class="remark-col"></th>  
    <th class="num-col">${f1RightS}</th><th class="num-col">${f1RightB}</th><th class="num-col">${f1RightH}</th><th class="remark-col"></th>  
  </tr></table></div>`;  
  
  // --- 2nd Floor (Right Side) ---  
  html += `<div class="floor-section">  
    <h2>2nd Floor</h2>  
    <table>  
      <tr>  
        <th class="row-col" rowspan="2">Row</th>  
        <th colspan="4">Left (L)</th>  
        <th colspan="4">Right (R)</th>  
      </tr>  
      <tr>  
        <th class="num-col">S</th><th class="num-col">B</th><th class="num-col">H</th><th class="remark-col">Remark</th>  
        <th class="num-col">S</th><th class="num-col">B</th><th class="num-col">H</th><th class="remark-col">Remark</th>  
      </tr>`;  
  
  let f2LeftS = 0, f2LeftB = 0, f2LeftH = 0;  
  let f2RightS = 0, f2RightB = 0, f2RightH = 0;  
    
  for(let r=1; r<=ROWS; r++){  
    const left = data.f['2'][r+'L'] || {s:0,b:0,h:0,r:''};  
    const right = data.f['2'][r+'R'] || {s:0,b:0,h:0,r:''};  
      
    f2LeftS += left.s;  
    f2LeftB += left.b;  
    f2LeftH += left.h;  
      
    f2RightS += right.s;  
    f2RightB += right.b;  
    f2RightH += right.h;  
  
    html += `<tr>  
      <td class="row-col"><strong>${r}</strong></td>  
      <td class="num-col">${left.s}</td><td class="num-col">${left.b}</td><td class="num-col">${left.h}</td><td class="remark-col">${left.r}</td>  
      <td class="num-col">${right.s}</td><td class="num-col">${right.b}</td><td class="num-col">${right.h}</td><td class="remark-col">${right.r}</td>  
    </tr>`;  
  }  
    
  const f2TotalS = f2LeftS + f2RightS;  
  const f2TotalB = f2LeftB + f2RightB;  
  const f2TotalH = f2LeftH + f2RightH;  
    
  html += `<tr class="subtotal">  
    <th class="row-col" colspan="1">2nd Floor Total</th>  
    <th class="num-col">${f2LeftS}</th><th class="num-col">${f2LeftB}</th><th class="num-col">${f2LeftH}</th><th class="remark-col"></th>  
    <th class="num-col">${f2RightS}</th><th class="num-col">${f2RightB}</th><th class="num-col">${f2RightH}</th><th class="remark-col"></th>  
  </tr></table></div></div>`;  
  
  const totalS = f1TotalS + f2TotalS;  
  const totalB = f1TotalB + f2TotalB;  
  const totalH = f1TotalH + f2TotalH;  
    
  html += `<div class="total-section">  
    <table class="total-table">  
      <tr class="total">  
        <th colspan="3">GRAND TOTAL</th>  
        <th>Small: ${totalS}</th>  
        <th>Big: ${totalB}</th>  
        <th>Harvest: ${totalH}</th>  
        <th>Weight: ${weight}g</th>  
      </tr>  
    </table>  
  </div>  
  
  <div class="footer">  
    Generated by Swiftlet Farm Management System  
  </div>  
  </body></html>`;  
  
  const win = window.open('', '_blank');  
  win.document.write(html);  
  win.document.close();  
  setTimeout(() => win.print(), 600);  
}  
  
function edit(id, rec) {  
  document.getElementById('modal').innerHTML = `<div class="modal"><div class="box">  
    <h3>${id} - Floor ${floor}</h3>  
      
    <div class="ctrl-label small">Small</div>  
    <div class="ctrl small">  
      <button class="modal-control-btn minus" onclick="v(0,-1)">-</button>  
      <div class="num" id="v0">${rec.s}</div>  
      <button class="modal-control-btn plus" onclick="v(0,1)">+</button>  
    </div>  
      
    <div class="ctrl-label big">Big</div>  
    <div class="ctrl big">  
      <button class="modal-control-btn minus" onclick="v(1,-1)">-</button>  
      <div class="num" id="v1">${rec.b}</div>  
      <button class="modal-control-btn plus" onclick="v(1,1)">+</button>  
    </div>  
      
    <div class="ctrl-label harvest">Harvest</div>  
    <div class="ctrl harvest">  
      <button class="modal-control-btn minus" onclick="v(2,-1)">-</button>  
      <div class="num" id="v2">${rec.h}</div>  
      <button class="modal-control-btn plus" onclick="v(2,1)">+</button>  
    </div>  
      
    <textarea id="r" placeholder="Remarks">${rec.r||''}</textarea>  
    <div class="acts">  
      <button class="modal-btn ok" onclick="ok('${id}')"><i class="fas fa-check"></i> OK</button>  
      <button class="modal-btn clear" onclick="clr()"><i class="fas fa-eraser"></i> Clear</button>  
      <button class="modal-btn cancel" onclick="hide()"><i class="fas fa-times"></i> Cancel</button>  
    </div>  
  </div></div>`;  
  document.getElementById('modal').style.display='flex';  
}  
  
window.v = (i,d) => { const e=document.getElementById('v'+i); e.innerText=Math.max(0,+e.innerText+d); };  
window.ok = id => { saveRec(id, {s:+document.getElementById('v0').innerText, b:+document.getElementById('v1').innerText, h:+document.getElementById('v2').innerText, r:document.getElementById('r').value}); hide(); show(); };  
window.clr = () => {   
  document.getElementById('v0').innerText = 0;  
  document.getElementById('v1').innerText = 0;  
  document.getElementById('v2').innerText = 0;  
  document.getElementById('r').value = '';  
};  
function hide() { document.getElementById('modal').style.display='none'; }  
function saveRec(id, obj) {  
  const k=key(), o=load(); if(!o[k]) o[k]={f:{'1':{},'2':{}}, weight: 0};  
  if(obj.s+obj.b+obj.h==0 && !obj.r) delete o[k].f[floor][id];  
  else o[k].f[floor][id]=obj;  
  save(o);  
}  
  
// 重量输入框事件处理 - 防止以0开头  
document.getElementById('totalWeight').addEventListener('input', function(e) {  
  let value = e.target.value;  
    
  // 如果输入以0开头且不是"0."，则移除开头的0  
  if (value.length > 1 && value.startsWith('0') && value[1] !== '.') {  
    e.target.value = value.replace(/^0+/, '');  
  }  
    
  // 如果只剩下一个0，保持为0  
  if (value === '') {  
    e.target.value = '0';  
  }  
});  
  
document.getElementById('hist').onclick = () => {  
  const o = load();  
  const keys = Object.keys(o).sort();  
  if(keys.length === 0) { alert('No history available'); return; }  
  let modalHtml = `<div class="modal"><div class="box">  
    <h3><i class="fas fa-history"></i> History</h3>  
    <div class="history-search">  
      <input type="text" id="histSearch" placeholder="Search history..." oninput="filterHist()">  
    </div>  
    <ul id="histList" class="history-list">`;  
  keys.forEach(k => {  
    const [farm, datePart] = k.split('_');  
    modalHtml += `<li class="history-item" data-key="${k}">  
      <span>${farm}_${datePart}</span>  
      <button class="load-btn" onclick="loadHist('${k}')"><i class="fas fa-download"></i> Load</button>  
    </li>`;  
  });  
  modalHtml += `</ul>  
    <button class="close-btn" onclick="hide()"><i class="fas fa-times"></i> Close</button>  
  </div></div>`;  
  document.getElementById('modal').innerHTML = modalHtml;  
  document.getElementById('modal').style.display = 'flex';  
};  
  
window.filterHist = () => {  
  const input = document.getElementById('histSearch').value.toLowerCase();  
  const lis = document.querySelectorAll('#histList li');  
  lis.forEach(li => {  
    const key = li.textContent.toLowerCase();  
    li.style.display = key.includes(input) ? '' : 'none';  
  });  
};  
  
window.loadHist = (k) => {  
  const [farm, datePart] = k.split('_');  
  const match = farm.match(/([A-Z])(\d+)/);  
  if (match) {  
    document.getElementById('type').value = match[1];  
    noEl.value = match[2];  
    document.getElementById('date').value = datePart;  
  }  
  hide();  
  show();  
};  
  
document.querySelectorAll('.tab').forEach(t => t.onclick = () => {  
  document.querySelectorAll('.tab').forEach(x => x.classList.remove('active'));  
  t.classList.add('active');  
  floor = t.dataset.f;  
  show();  
});  
  
document.getElementById('clearAll').onclick = () => {  
  if(confirm('Clear ALL data on this form (both floors and weight)?')) {  
    const k = key(), o = load();  
    delete o[k];  
    save(o);  
    document.getElementById('totalWeight').value = 0;  
    show();  
  }  
};  
  
document.getElementById('save').onclick = () => {  
  const k = key(), o = load();  
  if (!o[k]) o[k] = {f:{'1':{},'2':{}}, weight: 0};  
    
  o[k].weight = parseFloat(document.getElementById('totalWeight').value) || 0;  
    
  save(o);  
  document.getElementById('saveNotice').style.display = 'block';  
  setTimeout(() => document.getElementById('saveNotice').style.display = 'none', 3000);  
  show();  
};  
  
document.getElementById('date').value = new Date().toLocaleDateString('en-GB');  
document.getElementById('type').onchange = noEl.onchange = document.getElementById('date').oninput = show;  
  
flatpickr("#date", {  
  dateFormat: "d/m/Y",  
  locale: "en",  
  disableMobile: false,  
  clickOpens: true,  
  position: "auto",  
  allowInput: true,  
  static: false  
});  
show();  
</script>  
  
</body>  
</html>
