# Red Hat Ansible Automation Platform

## Roteiros para demonstração da plataforma de automação Red Hat.

A proposta inicial deste projeto é realizar o deploy de um cenário Web composto por:

* 1 balanceador HAProxy
* 2 nodes Apache Web Server

A infraestrutura utilizada são máquinas virtuais Red Hat Enterprise Linux 8.5 rodando no VirtualBox.
Obs.: O projeto está em um estágio inicial.

Cenário

                             Apache1
                            /
Internet ----> HAProxy ----> 
                            \
                             Apache2

Playbooks

frontend.yml          : deploy do HAProxy
backend.yml           : deploy do Apache no hostgroup backend
valida_ambiente.yml   : testa e valida acesso via URL
cleanup.yml           : undeploy do HAProxy e Apache
hosts                 : arquivo inventário utilizado

 