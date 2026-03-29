# -#!/usr/bin/env python
# -*- coding: utf-8 -*-
"""
AI交易系统 - 配置向导
"""

import os
import json
from pathlib import Path

def print_header():
    print("\n" + "="*50)
    print("  AI 量化交易系统 - 配置向导")
    print("="*50 + "\n")

def get_user_input(prompt, default=None):
    """获取用户输入"""
    if default:
        prompt = f"{prompt} [{default}]: "
    else:
        prompt = f"{prompt}: "
    
    value = input(prompt).strip()
    return value if value else default

def configure_strategy():
    """配置策略参数"""
    print("\n📊 策略参数配置")
    print("-" * 50)
    
    config = {
        'ma_short': int(get_user_input("短期均线周期", "5")),
        'ma_medium': int(get_user_input("中期均线周期", "10")),
        'ma_long': int(get_user_input("长期均线周期", "20")),
        'rsi_overbought': int(get_user_input("RSI超买线", "75")),
        'rsi_oversold': int(get_user_input("RSI超卖线", "25")),
    }
    
    return config

def configure_risk():
    """配置风控参数"""
    print("\n🛡️ 风险管理配置")
    print("-" * 50)
    
    config = {
        'max_position_size': float(get_user_input("单笔最大仓位(%)", "10")) / 100,
        'max_daily_loss': float(get_user_input("日最大亏损(%)", "5")) / 100,
        'stop_loss_pct': float(get_user_input("止损(%)", "2")) / 100,
        'take_profit_pct': float(get_user_input("止盈(%)", "5")) / 100,
    }
    
    return config

def configure_account():
    """配置账户参数"""
    print("\n💰 账户配置")
    print("-" * 50)
    
    config = {
        'initial_capital': int(get_user_input("初始资金(元)", "1000000")),
        'commission_rate': float(get_user_input("手续费率(‰)", "2")) / 1000,
        'slippage': float(get_user_input("滑点(元)", "5")),
    }
    
    return config

def configure_wuxianyi():
    """配置无限易连接"""
    print("\n🔗 无限易连接配置")
    print("-" * 50)
    
    use_wuxianyi = get_user_input("是否使用默认密码（y/n）：", "y")
    if use_wuxianyi:
        config = {
            "enabled": True,
            "host": get_user_input("服务器地址", "localhost"),
            "port": int(get_user_input("端口号", "9999")),
            "account": get_user_input("18636310641", "18636310641"),
            "password": get_user_input("31064", "31064")
        }
        # 请输入无限易模拟盘的账户和密码，默认使用示例账户
    else:
        config = {'enabled': False}
    return config

def save_config(config):
    """保存配置"""
    config_file = Path(__file__).parent / 'config.json'
    
    with open(config_file, 'w', encoding='utf-8') as f:
        json.dump(config, f, indent=2, ensure_ascii=False)
    
    print(f"\n✅ 配置已保存到 {config_file}")

def main():
    print_header()
    
    print("本向导将帮助你配置AI交易系统")
    print("按 Enter 使用默认值，或输入自定义值\n")
    
    config = {
        'strategy': configure_strategy(),
        'risk': configure_risk(),
        'account': configure_account(),
        'wuxianyi': configure_wuxianyi(),
    }
    
    # 显示配置摘要
    print("\n" + "="*50)
    print("📋 配置摘要")
    print("="*50)
    print(json.dumps(config, indent=2, ensure_ascii=False))
    
    # 确认保存
    confirm = get_user_input("\n是否保存配置(y/n)", "y").lower() == 'y'
    
    if confirm:
        save_config(config)
        print("\n🎉 配置完成！现在可以运行交易系统了")
        print("   运行: python main.py backtest --symbol 螺纹钢 --days 100")
    else:
        print("\n⚠️ 配置未保存")

if __name__ == '__main__':
    main()
    