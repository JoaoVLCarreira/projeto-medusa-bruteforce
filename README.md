# projeto-medusa-bruteforce
Aprendizado de bruteforce usando Kali Linux e Metasploitable 2 no Proxmox

## Objetivo do projeto:
  Implementar, documentar e compartilhar um projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (por exemplo, Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

## Estrutura do projeto:
  Hypervisior: Proxmox VE
  Kali Linux
  
  - VMBR0: Rede de gerência/internet para atualizações de pacotes
    
  - VMBR1: Rede interna isolada, compartilhada com o metasploitable 2
    
  - IP configurado: 192.168.100.10/24
    
  Metasploitable 2
  
  - VMBR1: Somente rede interna isolada, sem acesso externo
    
  - IP configurado: 192.168.100.20/24

---------------------------------------------------------------------------------------------    
<img width="1364" height="529" alt="image" src="https://github.com/user-attachments/assets/e49db970-828f-4c79-88aa-053a53eb5ef5" />
