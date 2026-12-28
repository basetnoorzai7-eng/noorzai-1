# Карта зависимостей протоколов

```mermaid
graph TD
    subgraph L2_L3["Канальный и сетевой уровни"]
        Ethernet --> IP
        WiFi["WPA2 / WPA3 / RADIUS"] --> IP
        PPPoE --> IP
        IP --> ICMP
        IP --> IGMP
        BGP --> IP
    end

    subgraph L4["Транспорт и безопасность"]
        IP --> TCP
        IP --> UDP
        TCP --> TLS["TLS/SSL"]
        UDP --> QUIC
        UDP --> WireGuard
        IP --> IPsec
    end

    subgraph L7["Прикладной уровень"]
        DNS --> UDP
        DoH["DNS over HTTPS"] --> TLS
        DNSSEC --> DNS
        TCP --> HTTP
        TLS --> HTTPS
        HTTP --> WebSocket
        QUIC --> HTTPS
        TLS --> SMTP
        TLS --> IMAP
        TLS --> POP3
        TCP --> SSH
        TCP --> FTP
        TCP --> SMB
        TCP --> Modbus
        UDP --> WebRTC
        UDP --> SIP
        TCP --> RTSP
    end
```
