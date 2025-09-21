## Компиляция файла:
cd "/mnt/c/Users/User/YandexDisk/Projects/00. PIE/02. Brutus/cmd/mqttreceiver"


$env:GOOS = "linux"
$env:GOARCH = "arm"
$env:GOARM = "7"
$env:CGO_ENABLED = "0"
go build -o mqttreceiver-armv7 .

$env:GOOS = "linux"
$env:GOARCH = "arm64"
$env:CGO_ENABLED = "0"
go build -o mqttreceiver-arm64 .

$env:GOOS = "darwin"
$env:GOARCH = "amd64"
$env:CGO_ENABLED = "0"
go build -o mqttreceiver-macos-amd64 .

$env:GOOS = "windows"
$env:GOARCH = "amd64"
$env:CGO_ENABLED = "0"
go build -o mqttreceiver-windows-amd64.exe .


	/usr/local/bin/mqttreceiver         # Бинарник
	/etc/mqttreceiver/env.conf          # Конфиг
	/etc/systemd/system/mqttreceiver.service  # Сервис
	/var/lib/mqttreceiver/brutus.db     # Файл БД

1. Создаем сервис mqttreceiver.service:
	[Unit]
	Description=MQTT Receiver Service (Root)
	After=network.target
	
	[Service]
	Type=simple
	User=root
	Group=root
	WorkingDirectory=/var/lib/mqttreceiver
	EnvironmentFile=/etc/mqttreceiver/env.conf
	
	ExecStart=/usr/local/bin/mqttreceiver-armv7 \
	  --broker ${MQTT_BROKER} \
	  --client-id ${MQTT_CLIENT_ID} \
	  --db ${DB_FILE} \
	  --grpc-port ${GRPC_PORT} \
	  --metrics-port ${METRICS_PORT} \
	  --log-level ${LOG_LEVEL}
	
	Restart=on-failure
	RestartSec=5
	StandardOutput=journal
	StandardError=journal
	
	[Install]
	WantedBy=multi-user.target
2. Выдаем права переносим конфиг и создаем БД и настраиваем директории:
	sudo chmod +x /etc/mqttreceiver/.env
	sudo chmod +x /usr/local/bin/mqttreceiver
	sudo chmod +x /var/lib/mqttreceiver/brutus.db

3. Запускаем сервис
	sudo systemctl daemon-reload
	sudo systemctl enable --now mqttreceiver
	sudo journalctl -u mqttreceiver -f 
