# Лабораторна робота №5. Транспортний рівень: TCP і UDP, навантажувальне тестування за допомогою iperf

**Виконав:** Пруднік Дмитро, група ІК-34

## Тестове оточення (один комп'ютер)

Сервер iperf: PC1 (Lubuntu 24.04), `veth-pc1` 10.0.0.1/24.
Клієнт iperf: PC2, ізольований мережний простір імен Linux `pc2`, `veth-pc2` 10.0.0.2/24.
iperf 2.1.9, Wireshark 4.2.2, gnuplot 6.0.

Для тестів TCP/UDP швидкість віртуального каналу обмежено до 100 Мбіт/с (емуляція Fast Ethernet), для навантажувальних тестів обмеження знято.

```bash
sudo apt install -y iperf gnuplot
sudo ip netns add pc2
sudo ip link add veth-pc1 type veth peer name veth-pc2
sudo ip link set veth-pc2 netns pc2
sudo ip addr add 10.0.0.1/24 dev veth-pc1 && sudo ip link set veth-pc1 up
sudo ip netns exec pc2 ip addr add 10.0.0.2/24 dev veth-pc2
sudo ip netns exec pc2 ip link set veth-pc2 up
sudo ip netns exec pc2 tc qdisc add dev veth-pc2 root tbf rate 100mbit burst 64kb latency 50ms
```

![install](lab5_01_iperf_install.png)

## 1. TCP

```bash
iperf -s                                          # PC1
sudo ip netns exec pc2 iperf -c 10.0.0.1 -i 1     # PC2
```

Результат: 116 МБайт за 10 с, **95,7 Мбіт/с**. У Wireshark: тристороннє рукостискання SYN → SYN, ACK → ACK, далі дані PSH, ACK з підтвердженнями ACK.

![server](lab5_02_tcp_server.png)
![client](lab5_03_tcp_client.png)
![handshake](lab5_04_wireshark_handshake.png)

## 2. UDP

```bash
iperf -s -u -i 1                                               # PC1
sudo ip netns exec pc2 iperf -c 10.0.0.1 -u -i 1               # PC2, 1 Мбіт/с
sudo ip netns exec pc2 iperf -c 10.0.0.1 -u -i 1 -b 150M -t 5  # PC2, 150 Мбіт/с
```

| Тест | Швидкість | Втрати | Jitter |
|---|---|---|---|
| UDP за замовчуванням | 1,05 Мбіт/с | 0/895 (0%) | 0,005 мс |
| UDP -b 150M | 97,3 Мбіт/с | 0/41451 (0%) | 0,224 мс |

![server](lab5_05_udp_server.png)
![client](lab5_06_udp_client.png)
![wireshark](lab5_07_wireshark_udp.png)

## 3. Навантажувальне тестування

### MTBF (TCP, 30 с): [bashTCP](bashTCP), [plotTCP.gpi](plotTCP.gpi)

```bash
sudo ip netns exec pc2 ./bashTCP 10.0.0.1 10.0.0.2
./plotTCP.gpi
```

![mtbf](lab5_08_mtbf_script.png)
![graph](lab5_09_mtbf_graph.png)

### UDP великими пакетами (навантаження на пам'ять) і малими пакетами (навантаження на CPU), 30 с, без обмеження швидкості

```bash
sudo ip netns exec pc2 iperf -c 10.0.0.1 -i 1 -t 30 -b 70G -l 65000 -u
sudo ip netns exec pc2 iperf -c 10.0.0.1 -i 1 -t 30 -b 3G -l 1000 -u
vmstat 1 35
```

| Тест | Задано | Досягнуто (клієнт) | Втрати | CPU sy / id | Переривання / перемикання контексту, за с |
|---|---|---|---|---|---|
| -l 65000 | 70 Гбіт/с | 7,58 Гбіт/с, 26,5 ГБ | 4099/437488 (0,94%) | 27–31% / 35–72% | ~3–4 тис. / ~30 тис. |
| -l 1000 | 3 Гбіт/с | 1,29 Гбіт/с, 4,50 ГБ | 33543/4831842 (0,69%) | 36–39% / 31–58% | ~50–70 тис. / ~200–350 тис. |

![big](lab5_10_udp_big_packets.png)
![vmstat big](lab5_11_vmstat_big.png)
![small](lab5_12_udp_small_packets.png)
![vmstat small](lab5_13_vmstat_small.png)
