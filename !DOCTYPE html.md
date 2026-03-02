<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
    <meta name="apple-mobile-web-app-capable" content="yes">  
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">  
    <title>NoNo Journal 2026</title>  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
            -webkit-tap-highlight-color: transparent;  
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;  
        }  
  
        :root {  
            --primary: #00d4ff;  
            --primary-dark: #00a8cc;  
            --success: #00ff88;  
            --danger: #ff4757;  
            --warning: #ffa502;  
            --bg: #0a0e27;  
            --surface: #161b3d;  
            --surface-light: #1e2542;  
            --surface-hover: #252d52;  
            --text: #ffffff;  
            --text-muted: #8b92b4;  
            --border: #2d3561;  
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.4);  
            --glow-success: 0 0 20px rgba(0, 255, 136, 0.3);  
            --glow-danger: 0 0 20px rgba(255, 71, 87, 0.3);  
        }  
  
        body {  
            background: linear-gradient(135deg, var(--bg) 0%, #0f1535 100%);  
            color: var(--text);  
            min-height: 100vh;  
            padding-bottom: 120px;  
            overflow-x: hidden;  
        }  
  
        /* Header Section */  
        .header {  
            background: linear-gradient(135deg, rgba(0, 212, 255, 0.1) 0%, rgba(0, 168, 204, 0.05) 100%);  
            backdrop-filter: blur(20px);  
            border-bottom: 1px solid rgba(0, 212, 255, 0.2);  
            padding: 2rem 1.5rem;  
            position: sticky;  
            top: 0;  
            z-index: 1000;  
            box-shadow: var(--shadow);  
        }  
  
        .header-content {  
            max-width: 800px;  
            margin: 0 auto;  
        }  
  
        .header h1 {  
            font-size: 1.75rem;  
            font-weight: 800;  
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
            margin-bottom: 0.5rem;  
            letter-spacing: -0.5px;  
        }  
  
        .header-subtitle {  
            color: var(--text-muted);  
            font-size: 0.9rem;  
            font-weight: 500;  
        }  
  
        /* Total P&L Card */  
        .total-card {  
            background: linear-gradient(135deg, rgba(22, 27, 61, 0.8) 0%, rgba(30, 37, 66, 0.8) 100%);  
            backdrop-filter: blur(20px);  
            border: 1px solid rgba(0, 212, 255, 0.2);  
            border-radius: 24px;  
            padding: 2rem;  
            margin: 1.5rem;  
            text-align: center;  
            position: relative;  
            overflow: hidden;  
            box-shadow: var(--shadow);  
        }  
  
        .total-card::before {  
            content: '';  
            position: absolute;  
            top: -50%;  
            left: -50%;  
            width: 200%;  
            height: 200%;  
            background: radial-gradient(circle, rgba(0, 212, 255, 0.1) 0%, transparent 70%);  
            animation: pulse 4s ease-in-out infinite;  
        }  
  
        @keyframes pulse {  
            0%, 100% { transform: scale(1); opacity: 0.5; }  
            50% { transform: scale(1.1); opacity: 0.8; }  
        }  
  
        .total-label {  
            color: var(--text-muted);  
            font-size: 0.875rem;  
            text-transform: uppercase;  
            letter-spacing: 2px;  
            font-weight: 600;  
            position: relative;  
            z-index: 1;  
        }  
  
        .total-amount {  
            font-size: 3.5rem;  
            font-weight: 900;  
            margin-top: 0.5rem;  
            position: relative;  
            z-index: 1;  
            text-shadow: 0 0 30px currentColor;  
            transition: all 0.3s ease;  
        }  
  
        .total-amount.positive {  
            color: var(--success);  
            text-shadow: var(--glow-success);  
        }  
  
        .total-amount.negative {  
            color: var(--danger);  
            text-shadow: var(--glow-danger);  
        }  
  
        /* Month Navigation */  
        .month-nav-container {  
            position: sticky;  
            top: 100px;  
            z-index: 999;  
            background: linear-gradient(to bottom, var(--bg) 0%, transparent 100%);  
            padding: 1rem 0;  
        }  
  
        .month-nav {  
            display: flex;  
            overflow-x: auto;  
            gap: 0.75rem;  
            padding: 0.5rem 1.5rem;  
            scrollbar-width: none;  
            -webkit-overflow-scrolling: touch;  
        }  
  
        .month-nav::-webkit-scrollbar {  
            display: none;  
        }  
  
        .month-btn {  
            flex-shrink: 0;  
            padding: 0.875rem 1.5rem;  
            border: 2px solid var(--border);  
            background: var(--surface);  
            color: var(--text-muted);  
            border-radius: 16px;  
            font-weight: 700;  
            font-size: 0.9rem;  
            cursor: pointer;  
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);  
            white-space: nowrap;  
            position: relative;  
            overflow: hidden;  
        }  
  
        .month-btn::before {  
            content: '';  
            position: absolute;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);  
            opacity: 0;  
            transition: opacity 0.3s ease;  
            z-index: 0;  
        }  
  
        .month-btn span {  
            position: relative;  
            z-index: 1;  
        }  
  
        .month-btn.active {  
            border-color: var(--primary);  
            color: var(--text);  
            transform: translateY(-2px);  
            box-shadow: 0 8px 24px rgba(0, 212, 255, 0.3);  
        }  
  
        .month-btn.active::before {  
            opacity: 1;  
        }  
  
        .month-btn:hover {  
            transform: translateY(-2px);  
            border-color: var(--primary);  
            color: var(--text);  
        }  
  
        /* Month Sections */  
        .month-section {  
            display: none;  
            padding: 1.5rem;  
            max-width: 800px;  
            margin: 0 auto;  
            animation: slideIn 0.4s cubic-bezier(0.4, 0, 0.2, 1);  
        }  
  
        .month-section.active {  
            display: block;  
        }  
  
        @keyframes slideIn {  
            from { opacity: 0; transform: translateY(20px); }  
            to { opacity: 1; transform: translateY(0); }  
        }  
  
        .month-header {  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
            margin-bottom: 1.5rem;  
            padding: 0 0.5rem;  
        }  
  
        .month-title {  
            font-size: 1.75rem;  
            font-weight: 800;  
            background: linear-gradient(135deg, var(--text) 0%, var(--text-muted) 100%);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
        }  
  
        .month-pl-badge {  
            font-size: 1.25rem;  
            font-weight: 800;  
            padding: 0.75rem 1.25rem;  
            border-radius: 16px;  
            background: var(--surface);  
            border: 2px solid var(--border);  
            transition: all 0.3s ease;  
        }  
  
        .month-pl-badge.positive {  
            color: var(--success);  
            border-color: var(--success);  
            background: rgba(0, 255, 136, 0.1);  
            box-shadow: var(--glow-success);  
        }  
  
        .month-pl-badge.negative {  
            color: var(--danger);  
            border-color: var(--danger);  
            background: rgba(255, 71, 87, 0.1);  
            box-shadow: var(--glow-danger);  
        }  
  
        /* Input Form */  
        .input-form {  
            background: var(--surface);  
            border-radius: 24px;  
            padding: 1.5rem;  
            margin-bottom: 1.5rem;  
            border: 1px solid var(--border);  
            box-shadow: var(--shadow);  
        }  
  
        .form-grid {  
            display: grid;  
            grid-template-columns: 1fr 1fr;  
            gap: 1rem;  
        }  
  
        .input-group {  
            display: flex;  
            flex-direction: column;  
            gap: 0.5rem;  
        }  
  
        .input-group.full-width {  
            grid-column: 1 / -1;  
        }  
  
        .input-group.half-width {  
            grid-column: span 1;  
        }  
  
        @media (min-width: 640px) {  
            .form-grid {  
                grid-template-columns: repeat(4, 1fr);  
            }  
        }  
  
        .input-label {  
            font-size: 0.75rem;  
            color: var(--text-muted);  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            font-weight: 700;  
            display: flex;  
            align-items: center;  
            gap: 0.5rem;  
        }  
  
        .input-field {  
            background: var(--bg);  
            border: 2px solid var(--border);  
            color: var(--text);  
            padding: 1rem;  
            border-radius: 12px;  
            font-size: 1rem;  
            font-weight: 600;  
            width: 100%;  
            transition: all 0.3s ease;  
            outline: none;  
        }  
  
        .input-field:focus {  
            border-color: var(--primary);  
            box-shadow: 0 0 0 4px rgba(0, 212, 255, 0.1);  
            transform: translateY(-1px);  
        }  
  
        .input-field:hover {  
            border-color: var(--surface-hover);  
        }  
  
        textarea.input-field {  
            resize: vertical;  
            min-height: 80px;  
            font-family: inherit;  
        }  
  
        select.input-field {  
            cursor: pointer;  
            appearance: none;  
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='%238b92b4' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");  
            background-repeat: no-repeat;  
            background-position: right 1rem center;  
            background-size: 1.25rem;  
            padding-right: 3rem;  
        }  
  
        /* Live P&L Display */  
        .pl-live-container {  
            display: grid;  
            grid-template-columns: 1fr 1fr;  
            gap: 1rem;  
            margin-top: 1rem;  
            padding-top: 1rem;  
            border-top: 2px solid var(--border);  
        }  
  
        .pl-live-box {  
            background: var(--bg);  
            border-radius: 16px;  
            padding: 1.25rem;  
            text-align: center;  
            border: 2px solid var(--border);  
            transition: all 0.3s ease;  
        }  
  
        .pl-live-box.active-positive {  
            border-color: var(--success);  
            background: rgba(0, 255, 136, 0.05);  
            box-shadow: var(--glow-success);  
        }  
  
        .pl-live-box.active-negative {  
            border-color: var(--danger);  
            background: rgba(255, 71, 87, 0.05);  
            box-shadow: var(--glow-danger);  
        }  
  
        .pl-live-label {  
            font-size: 0.75rem;  
            color: var(--text-muted);  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            font-weight: 700;  
            margin-bottom: 0.5rem;  
        }  
  
        .pl-live-value {  
            font-size: 1.75rem;  
            font-weight: 900;  
            transition: all 0.3s ease;  
        }  
  
        .pl-live-value.positive {  
            color: var(--success);  
        }  
  
        .pl-live-value.negative {  
            color: var(--danger);  
        }  
  
        /* Buttons */  
        .btn {  
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);  
            color: var(--bg);  
            border: none;  
            padding: 1.25rem;  
            border-radius: 16px;  
            font-size: 1.1rem;  
            font-weight: 800;  
            cursor: pointer;  
            width: 100%;  
            margin-top: 1.5rem;  
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);  
            box-shadow: 0 8px 24px rgba(0, 212, 255, 0.3);  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            position: relative;  
            overflow: hidden;  
        }  
  
        .btn::after {  
            content: '';  
            position: absolute;  
            top: -50%;  
            left: -50%;  
            width: 200%;  
            height: 200%;  
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);  
            transform: rotate(30deg);  
            transition: all 0.6s;  
        }  
  
        .btn:hover::after {  
            left: 100%;  
        }  
  
        .btn:active {  
            transform: scale(0.98) translateY(2px);  
            box-shadow: 0 4px 12px rgba(0, 212, 255, 0.2);  
        }  
  
        /* Trade Cards */  
        .trades-list {  
            display: flex;  
            flex-direction: column;  
            gap: 1rem;  
        }  
  
        .trade-card {  
            background: var(--surface);  
            border-radius: 20px;  
            padding: 1.5rem;  
            border-left: 4px solid var(--primary);  
            position: relative;  
            box-shadow: var(--shadow);  
            transition: all 0.3s ease;  
            animation: cardSlideIn 0.4s ease;  
        }  
  
        @keyframes cardSlideIn {  
            from { opacity: 0; transform: translateX(-20px); }  
            to { opacity: 1; transform: translateX(0); }  
        }  
  
        .trade-card:hover {  
            transform: translateY(-2px);  
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.5);  
        }  
  
        .trade-card.profit {  
            border-left-color: var(--success);  
            background: linear-gradient(135deg, var(--surface) 0%, rgba(0, 255, 136, 0.05) 100%);  
        }  
  
        .trade-card.loss {  
            border-left-color: var(--danger);  
            background: linear-gradient(135deg, var(--surface) 0%, rgba(255, 71, 87, 0.05) 100%);  
        }  
  
        .trade-header {  
            display: flex;  
            justify-content: space-between;  
            align-items: flex-start;  
            margin-bottom: 1rem;  
        }  
  
        .trade-ticker {  
            font-size: 1.5rem;  
            font-weight: 900;  
            color: var(--primary);  
            letter-spacing: -0.5px;  
        }  
  
        .trade-meta {  
            display: flex;  
            gap: 0.75rem;  
            align-items: center;  
        }  
  
        .trade-type {  
            background: var(--bg);  
            padding: 0.5rem 1rem;  
            border-radius: 20px;  
            font-size: 0.875rem;  
            font-weight: 800;  
            text-transform: uppercase;  
            letter-spacing: 0.5px;  
            border: 2px solid var(--border);  
        }  
  
        .trade-date {  
            color: var(--text-muted);  
            font-size: 0.875rem;  
            font-weight: 600;  
        }  
  
        .trade-details {  
            display: grid;  
            grid-template-columns: repeat(2, 1fr);  
            gap: 0.75rem;  
            margin-bottom: 1rem;  
        }  
  
        .detail-item {  
            background: var(--bg);  
            padding: 0.875rem;  
            border-radius: 12px;  
            border: 1px solid var(--border);  
        }  
  
        .detail-label {  
            font-size: 0.7rem;  
            color: var(--text-muted);  
            text-transform: uppercase;  
            letter-spacing: 0.5px;  
            margin-bottom: 0.25rem;  
            font-weight: 700;  
        }  
  
        .detail-value {  
            font-size: 1.1rem;  
            font-weight: 700;  
            color: var(--text);  
        }  
  
        .trade-notes {  
            background: var(--bg);  
            border-radius: 12px;  
            padding: 1rem;  
            margin-top: 1rem;  
            border: 1px solid var(--border);  
            cursor: pointer;  
            transition: all 0.3s ease;  
        }  
  
        .trade-notes:hover {  
            border-color: var(--primary);  
        }  
  
        .notes-label {  
            font-size: 0.75rem;  
            color: var(--text-muted);  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            font-weight: 700;  
            margin-bottom: 0.5rem;  
            display: flex;  
            align-items: center;  
            gap: 0.5rem;  
        }  
  
        .notes-content {  
            font-size: 0.95rem;  
            line-height: 1.5;  
            color: var(--text);  
            word-wrap: break-word;  
        }  
  
        .trade-pl {  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
            padding-top: 1rem;  
            border-top: 2px solid var(--border);  
        }  
  
        .pl-amount {  
            font-size: 2rem;  
            font-weight: 900;  
        }  
  
        .pl-amount.positive {  
            color: var(--success);  
            text-shadow: var(--glow-success);  
        }  
  
        .pl-amount.negative {  
            color: var(--danger);  
            text-shadow: var(--glow-danger);  
        }  
  
        .pl-percent {  
            font-size: 1.25rem;  
            font-weight: 700;  
            padding: 0.5rem 1rem;  
            border-radius: 12px;  
            background: var(--bg);  
        }  
  
        .pl-percent.positive {  
            color: var(--success);  
            background: rgba(0, 255, 136, 0.1);  
        }  
  
        .pl-percent.negative {  
            color: var(--danger);  
            background: rgba(255, 71, 87, 0.1);  
        }  
  
        .delete-btn {  
            position: absolute;  
            top: 1rem;  
            right: 1rem;  
            background: var(--danger);  
            color: white;  
            border: none;  
            width: 36px;  
            height: 36px;  
            border-radius: 50%;  
            cursor: pointer;  
            font-size: 1.25rem;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            transition: all 0.3s ease;  
            box-shadow: 0 4px 12px rgba(255, 71, 87, 0.3);  
            z-index: 10;  
        }  
  
        .delete-btn:hover {  
            transform: scale(1.1) rotate(90deg);  
            box-shadow: 0 6px 20px rgba(255, 71, 87, 0.4);  
        }  
  
        /* Empty State */  
        .empty-state {  
            text-align: center;  
            padding: 4rem 2rem;  
            color: var(--text-muted);  
            background: var(--surface);  
            border-radius: 24px;  
            border: 2px dashed var(--border);  
        }  
  
        .empty-icon {  
            font-size: 4rem;  
            margin-bottom: 1.5rem;  
            opacity: 0.5;  
            animation: float 3s ease-in-out infinite;  
        }  
  
        @keyframes float {  
            0%, 100% { transform: translateY(0); }  
            50% { transform: translateY(-10px); }  
        }  
  
        .empty-text {  
            font-size: 1.25rem;  
            font-weight: 700;  
            margin-bottom: 0.5rem;  
        }  
  
        .empty-subtext {  
            font-size: 0.9rem;  
            opacity: 0.8;  
        }  
  
        /* Summary Section */  
        .summary-section {  
            display: none;  
            padding: 1.5rem;  
            max-width: 800px;  
            margin: 0 auto;  
            animation: slideIn 0.4s ease;  
        }  
  
        .summary-section.active {  
            display: block;  
        }  
  
        .summary-table {  
            width: 100%;  
            border-collapse: separate;  
            border-spacing: 0;  
            background: var(--surface);  
            border-radius: 20px;  
            overflow: hidden;  
            box-shadow: var(--shadow);  
            border: 1px solid var(--border);  
        }  
  
        .summary-table th {  
            background: var(--surface-light);  
            padding: 1.25rem 1.5rem;  
            text-align: left;  
            font-weight: 800;  
            text-transform: uppercase;  
            font-size: 0.875rem;  
            letter-spacing: 1px;  
            color: var(--text-muted);  
            border-bottom: 2px solid var(--border);  
        }  
  
        .summary-table td {  
            padding: 1.25rem 1.5rem;  
            border-bottom: 1px solid var(--border);  
            font-weight: 600;  
        }  
  
        .summary-table tr:last-child td {  
            border-bottom: none;  
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);  
            color: var(--bg);  
            font-weight: 900;  
            font-size: 1.1rem;  
        }  
  
        .summary-table tr:not(:last-child):hover td {  
            background: var(--surface-hover);  
        }  
  
        .month-pl-cell {  
            font-weight: 800;  
            font-size: 1.1rem;  
        }  
  
        .month-pl-cell.positive {  
            color: var(--success);  
        }  
  
        .month-pl-cell.negative {  
            color: var(--danger);  
        }  
  
        /* Goal Section */  
        .goal-container {  
            background: linear-gradient(135deg, rgba(255, 165, 2, 0.1) 0%, rgba(255, 165, 2, 0.05) 100%);  
            border: 2px solid var(--warning);  
            border-radius: 20px;  
            padding: 1.5rem;  
            margin-bottom: 1.5rem;  
            box-shadow: 0 8px 32px rgba(255, 165, 2, 0.2);  
        }  
  
        .goal-header {  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
            margin-bottom: 1rem;  
        }  
  
        .goal-title {  
            font-size: 1.1rem;  
            font-weight: 800;  
            color: var(--warning);  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            display: flex;  
            align-items: center;  
            gap: 0.5rem;  
        }  
  
        .goal-input-group {  
            display: flex;  
            gap: 0.75rem;  
            align-items: center;  
        }  
  
        .goal-input {  
            background: var(--bg);  
            border: 2px solid var(--warning);  
            color: var(--text);  
            padding: 0.75rem 1rem;  
            border-radius: 12px;  
            font-size: 1.1rem;  
            font-weight: 700;  
            width: 150px;  
            text-align: center;  
            outline: none;  
        }  
  
        .goal-input:focus {  
            box-shadow: 0 0 0 4px rgba(255, 165, 2, 0.2);  
        }  
  
        .goal-save-btn {  
            background: var(--warning);  
            color: var(--bg);  
            border: none;  
            padding: 0.75rem 1.25rem;  
            border-radius: 12px;  
            font-weight: 700;  
            cursor: pointer;  
            transition: all 0.3s ease;  
        }  
  
        .goal-save-btn:active {  
            transform: scale(0.95);  
        }  
  
        .goal-display {  
            font-size: 1.5rem;  
            font-weight: 900;  
            color: var(--warning);  
        }  
  
        .goal-progress-container {  
            margin-top: 1rem;  
        }  
  
        .goal-progress-header {  
            display: flex;  
            justify-content: space-between;  
            margin-bottom: 0.75rem;  
            font-weight: 700;  
            font-size: 0.95rem;  
        }  
  
        .goal-progress-bar {  
            height: 16px;  
            background: var(--bg);  
            border-radius: 12px;  
            overflow: hidden;  
            position: relative;  
            border: 2px solid rgba(255, 165, 2, 0.3);  
        }  
  
        .goal-progress-fill {  
            height: 100%;  
            background: linear-gradient(90deg, var(--warning) 0%, #ff6b6b 100%);  
            border-radius: 10px;  
            transition: width 0.8s cubic-bezier(0.4, 0, 0.2, 1);  
            box-shadow: 0 0 20px rgba(255, 165, 2, 0.5);  
            position: relative;  
            overflow: hidden;  
        }  
  
        .goal-progress-fill::after {  
            content: '';  
            position: absolute;  
            top: 0;  
            left: 0;  
            right: 0;  
            bottom: 0;  
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);  
            animation: shimmer 2s infinite;  
        }  
  
        @keyframes shimmer {  
            0% { transform: translateX(-100%); }  
            100% { transform: translateX(100%); }  
        }  
  
        .goal-status {  
            text-align: center;  
            margin-top: 0.75rem;  
            font-weight: 700;  
            font-size: 1rem;  
        }  
  
        .goal-status.achieved {  
            color: var(--success);  
            text-shadow: var(--glow-success);  
        }  
  
        .goal-status.pending {  
            color: var(--warning);  
        }  
  
        /* Toast Notification */  
        .toast {  
            position: fixed;  
            bottom: 30px;  
            left: 50%;  
            transform: translateX(-50%) translateY(100px);  
            background: var(--surface);  
            color: var(--text);  
            padding: 1.25rem 2.5rem;  
            border-radius: 16px;  
            font-weight: 700;  
            font-size: 1rem;  
            opacity: 0;  
            transition: all 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);  
            z-index: 10000;  
            box-shadow: var(--shadow);  
            border: 2px solid var(--border);  
            display: flex;  
            align-items: center;  
            gap: 0.75rem;  
        }  
  
        .toast.show {  
            opacity: 1;  
            transform: translateX(-50%) translateY(0);  
        }  
  
        .toast.success {  
            border-color: var(--success);  
            background: linear-gradient(135deg, var(--surface) 0%, rgba(0, 255, 136, 0.1) 100%);  
        }  
  
        .toast.error {  
            border-color: var(--danger);  
            background: linear-gradient(135deg, var(--surface) 0%, rgba(255, 71, 87, 0.1) 100%);  
        }  
  
        .toast-icon {  
            font-size: 1.5rem;  
        }  
  
        /* Stats Grid */  
        .stats-grid {  
            display: grid;  
            grid-template-columns: repeat(2, 1fr);  
            gap: 1rem;  
            margin-bottom: 1.5rem;  
        }  
  
        .stat-card {  
            background: var(--surface);  
            border-radius: 16px;  
            padding: 1.25rem;  
            border: 1px solid var(--border);  
            text-align: center;  
        }  
  
        .stat-value {  
            font-size: 1.75rem;  
            font-weight: 900;  
            color: var(--primary);  
            margin-bottom: 0.25rem;  
        }  
  
        .stat-label {  
            font-size: 0.875rem;  
            color: var(--text-muted);  
            font-weight: 600;  
            text-transform: uppercase;  
            letter-spacing: 0.5px;  
        }  
  
        /* Win Rate Bar */  
        .win-rate-container {  
            background: var(--surface);  
            border-radius: 16px;  
            padding: 1.5rem;  
            margin-bottom: 1.5rem;  
            border: 1px solid var(--border);  
        }  
  
        .win-rate-header {  
            display: flex;  
            justify-content: space-between;  
            margin-bottom: 1rem;  
            font-weight: 700;  
        }  
  
        .win-rate-bar {  
            height: 12px;  
            background: var(--bg);  
            border-radius: 10px;  
            overflow: hidden;  
            position: relative;  
        }  
  
        .win-rate-fill {  
            height: 100%;  
            background: linear-gradient(90deg, var(--success) 0%, #00d4ff 100%);  
            border-radius: 10px;  
            transition: width 0.6s cubic-bezier(0.4, 0, 0.2, 1);  
            box-shadow: 0 0 20px rgba(0, 255, 136, 0.4);  
        }  
  
        /* Responsive */  
        @media (max-width: 640px) {  
            .total-amount {  
                font-size: 2.5rem;  
            }  
              
            .trade-details {  
                grid-template-columns: 1fr;  
            }  
              
            .pl-live-container {  
                grid-template-columns: 1fr;  
            }  
              
            .goal-input {  
                width: 120px;  
                font-size: 1rem;  
            }  
        }  
  
        /* Scrollbar Styling */  
        ::-webkit-scrollbar {  
            width: 8px;  
            height: 8px;  
        }  
  
        ::-webkit-scrollbar-track {  
            background: var(--bg);  
        }  
  
        ::-webkit-scrollbar-thumb {  
            background: var(--surface-light);  
            border-radius: 4px;  
        }  
  
        ::-webkit-scrollbar-thumb:hover {  
            background: var(--primary);  
        }  
    </style>  
</head>  
<body>  
    <header class="header">  
        <div class="header-content">  
            <h1>📈 NoNo Trading Journal</h1>  
            <div class="header-subtitle">Options Trading P&L Tracker</div>  
        </div>  
    </header>  
  
    <div class="total-card">  
        <div class="total-label">Total P&L</div>  
        <div class="total-amount" id="totalPL">$0.00</div>  
    </div>  
  
    <div class="month-nav-container">  
        <div class="month-nav" id="monthNav">  
            <button class="month-btn active" onclick="showMonth(0)"><span>Jan</span></button>  
            <button class="month-btn" onclick="showMonth(1)"><span>Feb</span></button>  
            <button class="month-btn" onclick="showMonth(2)"><span>Mar</span></button>  
            <button class="month-btn" onclick="showMonth(3)"><span>Apr</span></button>  
            <button class="month-btn" onclick="showMonth(4)"><span>May</span></button>  
            <button class="month-btn" onclick="showMonth(5)"><span>Jun</span></button>  
            <button class="month-btn" onclick="showMonth(6)"><span>Jul</span></button>  
            <button class="month-btn" onclick="showMonth(7)"><span>Aug</span></button>  
            <button class="month-btn" onclick="showMonth(8)"><span>Sep</span></button>  
            <button class="month-btn" onclick="showMonth(9)"><span>Oct</span></button>  
            <button class="month-btn" onclick="showMonth(10)"><span>Nov</span></button>  
            <button class="month-btn" onclick="showMonth(11)"><span>Dec</span></button>  
            <button class="month-btn" onclick="showSummary()"><span>📊 Stats</span></button>  
        </div>  
    </div>  
  
    <div id="monthsContainer"></div>  
  
    <div class="summary-section" id="summarySection">  
        <h2 class="month-title" style="margin-bottom: 1.5rem;">Trading Statistics</h2>  
          
        <!-- Goal Setting Section -->  
        <div class="goal-container">  
            <div class="goal-header">  
                <div class="goal-title">🎯 Annual Goal</div>  
                <div class="goal-input-group">  
                    <span style="color: var(--text-muted); font-weight: 700;">$</span>  
                    <input type="number" class="goal-input" id="goalInput" placeholder="50000" onkeypress="handleGoalKeypress(event)">  
                    <button class="goal-save-btn" onclick="saveGoal()">Set Goal</button>  
                </div>  
            </div>  
            <div class="goal-display" id="goalDisplay" style="display: none;">  
                Target: <span id="goalAmount">$0</span>  
            </div>  
            <div class="goal-progress-container">  
                <div class="goal-progress-header">  
                    <span>Progress</span>  
                    <span id="goalPercentage">0%</span>  
                </div>  
                <div class="goal-progress-bar">  
                    <div class="goal-progress-fill" id="goalProgressFill" style="width: 0%"></div>  
                </div>  
                <div class="goal-status pending" id="goalStatus">  
                    📊 Keep trading to reach your goal!  
                </div>  
            </div>  
        </div>  
  
        <div class="stats-grid">  
            <div class="stat-card">  
                <div class="stat-value" id="totalTrades">0</div>  
                <div class="stat-label">Total Trades</div>  
            </div>  
            <div class="stat-card">  
                <div class="stat-value" id="winningTrades">0</div>  
                <div class="stat-label">Winners</div>  
            </div>  
            <div class="stat-card">  
                <div class="stat-value" id="losingTrades">0</div>  
                <div class="stat-label">Losers</div>  
            </div>  
            <div class="stat-card">  
                <div class="stat-value" id="avgReturn">0%</div>  
                <div class="stat-label">Avg Return</div>  
            </div>  
        </div>  
  
        <div class="win-rate-container">  
            <div class="win-rate-header">  
                <span>Win Rate</span>  
                <span id="winRateText">0%</span>  
            </div>  
            <div class="win-rate-bar">  
                <div class="win-rate-fill" id="winRateBar" style="width: 0%"></div>  
            </div>  
        </div>  
  
        <h3 class="month-title" style="font-size: 1.25rem; margin-bottom: 1rem;">Monthly Breakdown</h3>  
        <table class="summary-table">  
            <thead>  
                <tr>  
                    <th>Month</th>  
                    <th style="text-align: right;">P&L ($)</th>  
                </tr>  
            </thead>  
            <tbody id="summaryBody"></tbody>  
        </table>  
    </div>  
  
    <div class="toast" id="toast">  
        <span class="toast-icon">✓</span>  
        <span id="toastMessage">Trade saved!</span>  
    </div>  
  
    <script>  
        const months = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];  
        let tradesData = {};  
        let annualGoal = 0;  
  
        // Initialize data from localStorage  
        function initStorage() {  
            const stored = localStorage.getItem('trades2026');  
            const storedGoal = localStorage.getItem('annualGoal2026');  
              
            if (stored) {  
                tradesData = JSON.parse(stored);  
            } else {  
                months.forEach(month => {  
                    tradesData[month] = [];  
                });  
            }  
              
            if (storedGoal) {  
                annualGoal = parseFloat(storedGoal);  
                document.getElementById('goalInput').value = annualGoal;  
                updateGoalDisplay();  
            }  
        }  
  
        function saveToStorage() {  
            localStorage.setItem('trades2026', JSON.stringify(tradesData));  
        }  
  
        function saveGoal() {  
            const input = document.getElementById('goalInput');  
            const value = parseFloat(input.value);  
              
            if (isNaN(value) || value <= 0) {  
                showToast('Please enter a valid goal amount!', 'error');  
                return;  
            }  
              
            annualGoal = value;  
            localStorage.setItem('annualGoal2026', annualGoal);  
            updateGoalDisplay();  
            showToast('Goal saved successfully!', 'success');  
        }  
  
        function handleGoalKeypress(event) {  
            if (event.key === 'Enter') {  
                saveGoal();  
            }  
        }  
  
        function updateGoalDisplay() {  
            const goalDisplay = document.getElementById('goalDisplay');  
            const goalAmount = document.getElementById('goalAmount');  
              
            if (annualGoal > 0) {  
                goalDisplay.style.display = 'block';  
                goalAmount.textContent = '$' + annualGoal.toLocaleString('en-US');  
                updateGoalProgress();  
            }  
        }  
  
        function updateGoalProgress() {  
            if (annualGoal <= 0) return;  
              
            let totalPL = 0;  
            months.forEach(month => {  
                totalPL += tradesData[month].reduce((sum, t) => sum + t.plDollar, 0);  
            });  
              
            const percentage = Math.min(Math.max((totalPL / annualGoal) * 100, 0), 100);  
            const displayPercentage = ((totalPL / annualGoal) * 100).toFixed(1);  
              
            document.getElementById('goalPercentage').textContent = displayPercentage + '%';  
            document.getElementById('goalProgressFill').style.width = percentage + '%';  
              
            const statusEl = document.getElementById('goalStatus');  
            if (totalPL >= annualGoal) {  
                statusEl.textContent = '🎉 Goal Achieved! Great job!';  
                statusEl.className = 'goal-status achieved';  
            } else {  
                const remaining = annualGoal - totalPL;  
                statusEl.textContent = `📈 $${remaining.toLocaleString('en-US')} remaining to reach your goal`;  
                statusEl.className = 'goal-status pending';  
            }  
        }  
  
        function generateMonths() {  
            const container = document.getElementById('monthsContainer');  
              
            months.forEach((month, index) => {  
                const section = document.createElement('div');  
                section.className = `month-section ${index === 0 ? 'active' : ''}`;  
                section.id = `month-${index}`;  
                  
                section.innerHTML = `  
                    <div class="month-header">  
                        <h2 class="month-title">${month} 2026</h2>  
                        <div class="month-pl-badge" id="badge-${month}">$0.00</div>  
                    </div>  
                      
                    <div class="input-form">  
                        <div class="form-grid">  
                            <div class="input-group half-width">  
                                <label class="input-label">📅 Date</label>  
                                <input type="date" class="input-field" id="date-${month}">  
                            </div>  
                            <div class="input-group half-width">  
                                <label class="input-label">🏷️ Ticker</label>  
                                <input type="text" class="input-field" placeholder="TSLA" id="ticker-${month}" style="text-transform: uppercase;">  
                            </div>  
                            <div class="input-group half-width">  
                                <label class="input-label">📊 Type</label>  
                                <select class="input-field" id="type-${month}">  
                                    <option value="Call">Call</option>  
                                    <option value="Put">Put</option>  
                                </select>  
                            </div>  
                            <div class="input-group half-width">  
                                <label class="input-label">🎯 Strike</label>  
                                <input type="number" class="input-field" placeholder="650" id="strike-${month}">  
                            </div>  
                            <div class="input-group half-width">  
                                <label class="input-label">📥 Open ($)</label>  
                                <input type="number" step="0.01" class="input-field" placeholder="30.00" id="open-${month}" oninput="calculateLivePL('${month}')">  
                            </div>  
                            <div class="input-group half-width">  
                                <label class="input-label">📤 Close ($)</label>  
                                <input type="number" step="0.01" class="input-field" placeholder="35.00" id="close-${month}" oninput="calculateLivePL('${month}')">  
                            </div>  
                            <div class="input-group full-width">  
                                <label class="input-label">📝 Notes</label>  
                                <textarea class="input-field" placeholder="Add your trade notes here... (strategy, market conditions, lessons learned)" id="notes-${month}" rows="3"></textarea>  
                            </div>  
                        </div>  
                          
                        <div class="pl-live-container">  
                            <div class="pl-live-box" id="box-dollar-${month}">  
                                <div class="pl-live-label">P&L ($)</div>  
                                <div class="pl-live-value" id="live-dollar-${month}">$0.00</div>  
                            </div>  
                            <div class="pl-live-box" id="box-percent-${month}">  
                                <div class="pl-live-label">P&L (%)</div>  
                                <div class="pl-live-value" id="live-percent-${month}">0.00%</div>  
                            </div>  
                        </div>  
                          
                        <button class="btn" onclick="addTrade('${month}')">➕ Add Trade</button>  
                    </div>  
                      
                    <div class="trades-list" id="list-${month}"></div>  
                `;  
                  
                container.appendChild(section);  
            });  
        }  
  
        function calculateLivePL(month) {  
            const open = parseFloat(document.getElementById(`open-${month}`).value) || 0;  
            const close = parseFloat(document.getElementById(`close-${month}`).value) || 0;  
              
            // Standard options contract = 100 shares  
            const plDollar = (close - open) * 100;  
            const plPercent = open !== 0 ? ((close - open) / open) * 100 : 0;  
              
            const dollarBox = document.getElementById(`box-dollar-${month}`);  
            const percentBox = document.getElementById(`box-percent-${month}`);  
            const dollarDisplay = document.getElementById(`live-dollar-${month}`);  
            const percentDisplay = document.getElementById(`live-percent-${month}`);  
              
            // Reset classes  
            dollarBox.className = 'pl-live-box';  
            percentBox.className = 'pl-live-box';  
            dollarDisplay.className = 'pl-live-value';  
            percentDisplay.className = 'pl-live-value';  
              
            if (plDollar > 0) {  
                dollarBox.classList.add('active-positive');  
                percentBox.classList.add('active-positive');  
                dollarDisplay.classList.add('positive');  
                percentDisplay.classList.add('positive');  
            } else if (plDollar < 0) {  
                dollarBox.classList.add('active-negative');  
                percentBox.classList.add('active-negative');  
                dollarDisplay.classList.add('negative');  
                percentDisplay.classList.add('negative');  
            }  
              
            dollarDisplay.textContent = (plDollar >= 0 ? '+' : '') + '$' + plDollar.toFixed(2);  
            percentDisplay.textContent = (plPercent >= 0 ? '+' : '') + plPercent.toFixed(2) + '%';  
        }  
  
        function addTrade(month) {  
            const date = document.getElementById(`date-${month}`).value;  
            const ticker = document.getElementById(`ticker-${month}`).value.toUpperCase().trim();  
            const type = document.getElementById(`type-${month}`).value;  
            const strike = document.getElementById(`strike-${month}`).value;  
            const open = parseFloat(document.getElementById(`open-${month}`).value);  
            const close = parseFloat(document.getElementById(`close-${month}`).value);  
            const notes = document.getElementById(`notes-${month}`).value.trim();  
              
            if (!date || !ticker || isNaN(open) || isNaN(close)) {  
                showToast('Please fill in all required fields!', 'error');  
                return;  
            }  
              
            const plDollar = (close - open) * 100;  
            const plPercent = ((close - open) / open) * 100;  
              
            const trade = {  
                id: Date.now(),  
                date,  
                ticker,  
                type,  
                strike: strike || 'N/A',  
                open,  
                close,  
                plDollar,  
                plPercent,  
                notes: notes || '',  
                timestamp: new Date().toISOString()  
            };  
              
            tradesData[month].push(trade);  
            tradesData[month].sort((a, b) => new Date(a.date) - new Date(b.date));  
              
            saveToStorage();  
            renderTrades(month);  
            updateMonthBadge(month);  
            updateTotal();  
            updateStats();  
              
            // Clear form  
            document.getElementById(`date-${month}`).value = '';  
            document.getElementById(`ticker-${month}`).value = '';  
            document.getElementById(`strike-${month}`).value = '';  
            document.getElementById(`open-${month}`).value = '';  
            document.getElementById(`close-${month}`).value = '';  
            document.getElementById(`notes-${month}`).value = '';  
            calculateLivePL(month);  
              
            showToast('Trade added successfully!', 'success');  
        }  
  
        function deleteTrade(month, id) {  
            if (!confirm('Delete this trade?')) return;  
              
            tradesData[month] = tradesData[month].filter(t => t.id !== id);  
            saveToStorage();  
            renderTrades(month);  
            updateMonthBadge(month);  
            updateTotal();  
            updateStats();  
            showToast('Trade deleted', 'success');  
        }  
  
        function renderTrades(month) {  
            const container = document.getElementById(`list-${month}`);  
            const trades = tradesData[month];  
              
            if (trades.length === 0) {  
                container.innerHTML = `  
                    <div class="empty-state">  
                        <div class="empty-icon">📊</div>  
                        <div class="empty-text">No trades yet</div>  
                        <div class="empty-subtext">Add your first trade for ${month}</div>  
                    </div>  
                `;  
                return;  
            }  
              
            container.innerHTML = trades.map(trade => {  
                const dateObj = new Date(trade.date);  
                const dateStr = dateObj.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });  
                const isProfit = trade.plDollar >= 0;  
                const hasNotes = trade.notes && trade.notes.trim() !== '';  
                  
                return `  
                    <div class="trade-card ${isProfit ? 'profit' : 'loss'}">  
                        <button class="delete-btn" onclick="deleteTrade('${month}', ${trade.id})">×</button>  
                          
                        <div class="trade-header">  
                            <div>  
                                <div class="trade-ticker">${trade.ticker}</div>  
                                <div class="trade-date">${dateStr}</div>  
                            </div>  
                            <div class="trade-meta">  
                                <span class="trade-type">${trade.type}</span>  
                            </div>  
                        </div>  
                          
                        <div class="trade-details">  
                            <div class="detail-item">  
                                <div class="detail-label">Strike</div>  
                                <div class="detail-value">$${trade.strike}</div>  
                            </div>  
                            <div class="detail-item">  
                                <div class="detail-label">Open</div>  
                                <div class="detail-value">$${trade.open.toFixed(2)}</div>  
                            </div>  
                            <div class="detail-item">  
                                <div class="detail-label">Close</div>  
                                <div class="detail-value">$${trade.close.toFixed(2)}</div>  
                            </div>  
                            <div class="detail-item">  
                                <div class="detail-label">Contracts</div>  
                                <div class="detail-value">1</div>  
                            </div>  
                        </div>  
                          
                        ${hasNotes ? `  
                        <div class="trade-notes">  
                            <div class="notes-label">📝 Notes</div>  
                            <div class="notes-content">${trade.notes}</div>  
                        </div>  
                        ` : ''}  
                          
                        <div class="trade-pl">  
                            <div class="pl-amount ${isProfit ? 'positive' : 'negative'}">  
                                ${isProfit ? '+' : ''}$${trade.plDollar.toFixed(2)}  
                            </div>  
                            <div class="pl-percent ${isProfit ? 'positive' : 'negative'}">  
                                ${isProfit ? '+' : ''}${trade.plPercent.toFixed(2)}%  
                            </div>  
                        </div>  
                    </div>  
                `;  
            }).join('');  
        }  
  
        function updateMonthBadge(month) {  
            const total = tradesData[month].reduce((sum, t) => sum + t.plDollar, 0);  
            const badge = document.getElementById(`badge-${month}`);  
            badge.textContent = (total >= 0 ? '+' : '') + '$' + total.toLocaleString('en-US', {minimumFractionDigits: 2, maximumFractionDigits: 2});  
            badge.className = 'month-pl-badge ' + (total >= 0 ? 'positive' : 'negative');  
        }  
  
        function updateTotal() {  
            let total = 0;  
            months.forEach(month => {  
                total += tradesData[month].reduce((sum, t) => sum + t.plDollar, 0);  
            });  
              
            const totalEl = document.getElementById('totalPL');  
            totalEl.textContent = (total >= 0 ? '+' : '') + '$' + total.toLocaleString('en-US', {minimumFractionDigits: 2, maximumFractionDigits: 2});  
            totalEl.className = 'total-amount ' + (total >= 0 ? 'positive' : 'negative');  
        }  
  
        function updateStats() {  
            let totalTrades = 0;  
            let winners = 0;  
            let losers = 0;  
            let totalReturn = 0;  
            let monthPL = {};  
              
            months.forEach(month => {  
                const trades = tradesData[month];  
                totalTrades += trades.length;  
                winners += trades.filter(t => t.plDollar > 0).length;  
                losers += trades.filter(t => t.plDollar < 0).length;  
                totalReturn += trades.reduce((sum, t) => sum + t.plPercent, 0);  
                monthPL[month] = trades.reduce((sum, t) => sum + t.plDollar, 0);  
            });  
              
            const winRate = totalTrades > 0 ? (winners / totalTrades) * 100 : 0;  
            const avgReturn = totalTrades > 0 ? totalReturn / totalTrades : 0;  
              
            document.getElementById('totalTrades').textContent = totalTrades;  
            document.getElementById('winningTrades').textContent = winners;  
            document.getElementById('losingTrades').textContent = losers;  
            document.getElementById('avgReturn').textContent = (avgReturn >= 0 ? '+' : '') + avgReturn.toFixed(2) + '%';  
            document.getElementById('winRateText').textContent = winRate.toFixed(1) + '%';  
            document.getElementById('winRateBar').style.width = winRate + '%';  
              
            // Update summary table  
            const tbody = document.getElementById('summaryBody');  
            let grandTotal = 0;  
              
            tbody.innerHTML = months.map(month => {  
                const pl = monthPL[month];  
                grandTotal += pl;  
                return `  
                    <tr>  
                        <td>${month}</td>  
                        <td class="month-pl-cell ${pl >= 0 ? 'positive' : 'negative'}" style="text-align: right;">  
                            ${pl >= 0 ? '+' : ''}$${pl.toLocaleString('en-US', {minimumFractionDigits: 2, maximumFractionDigits: 2})}  
                        </td>  
                    </tr>  
                `;  
            }).join('') + `  
                <tr>  
                    <td>GRAND TOTAL</td>  
                    <td style="text-align: right;">  
                        ${grandTotal >= 0 ? '+' : ''}$${grandTotal.toLocaleString('en-US', {minimumFractionDigits: 2, maximumFractionDigits: 2})}  
                    </td>  
                </tr>  
            `;  
              
            // Update goal progress  
            updateGoalProgress();  
        }  
  
        function showMonth(index) {  
            document.querySelectorAll('.month-section').forEach(s => s.classList.remove('active'));  
            document.querySelectorAll('.month-btn').forEach(b => b.classList.remove('active'));  
            document.getElementById('summarySection').classList.remove('active');  
              
            document.getElementById(`month-${index}`).classList.add('active');  
            document.querySelectorAll('.month-btn')[index].classList.add('active');  
              
            window.scrollTo({ top: 0, behavior: 'smooth' });  
        }  
  
        function showSummary() {  
            document.querySelectorAll('.month-section').forEach(s => s.classList.remove('active'));  
            document.querySelectorAll('.month-btn').forEach(b => b.classList.remove('active'));  
              
            document.getElementById('summarySection').classList.add('active');  
            document.querySelectorAll('.month-btn')[12].classList.add('active');  
              
            updateStats();  
            window.scrollTo({ top: 0, behavior: 'smooth' });  
        }  
  
        function showToast(message, type = 'success') {  
            const toast = document.getElementById('toast');  
            const toastMessage = document.getElementById('toastMessage');  
            const toastIcon = toast.querySelector('.toast-icon');  
              
            toastMessage.textContent = message;  
            toast.className = 'toast ' + type;  
            toastIcon.textContent = type === 'success' ? '✓' : '⚠';  
              
            setTimeout(() => toast.classList.add('show'), 10);  
            setTimeout(() => toast.classList.remove('show'), 3000);  
        }  
  
        function init() {  
            initStorage();  
            generateMonths();  
            months.forEach(month => {  
                renderTrades(month);  
                updateMonthBadge(month);  
            });  
            updateTotal();  
            updateStats();  
        }  
  
        // Start the app  
        init();  
    </script>  
</body>  
</html>  
