Welcome to the a wiki!




import requests
import json
import time

symbol = 'XRP'
interval = 20  # 1分ごとにチェック

while True:
    try:
        symbol = 'XRP'

        response = requests.get(f'https://api.coin.z.com/public/v1/ticker?symbol={symbol}')
        data = response.json()
        current_price = float(data['data'][0]['last'])
        print(f'Time: {time.strftime("%Y-%m-%d %H:%M:%S")}, {symbol} Price: {current_price}')

    except Exception as e:
        print(f"An error occurred: {e}")

    try:
        symbol = 'BTC'

        response = requests.get(f'https://api.coin.z.com/public/v1/ticker?symbol={symbol}')
        data = response.json()
        current_price = float(data['data'][0]['last'])
        print(f'Time: {time.strftime("%Y-%m-%d %H:%M:%S")}, {symbol} Price: {current_price}')

    except Exception as e:
        print(f"An error occurred: {e}")


    time.sleep(interval)
