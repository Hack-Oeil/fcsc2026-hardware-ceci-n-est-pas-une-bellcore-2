# FCSC 2026 Ceci n'est pas une Bellcore 2/2

On augmente encore la difficulté en ayant un code qui protège l’exposant privé avec une division euclidienne (partage aléatoire de l’exposant).

Cette épreuve est vraiment très difficile, il est conseillé de débuter par l’épreuve 1/2. Par ailleurs l’épreuve peut être résolue dans un premier temps en local, avant de valider la résolution à l’aide du serveur.

La documentation de la machine virtuelle est disponible [sur cette page](https://hackropole.fr/fr/doc/vm2026/).

Auteur : Neige

Origine : [Ceci n'est pas une Bellcore 2/2](https://hackropole.fr/fr/challenges/hardware/fcsc2026-hardware-ceci-n-est-pas-une-bellcore-2/)


## Challenge
[files/ceci-n-est-pas-une-bellcore.py](files/ceci-n-est-pas-une-bellcore.py)
[files/RSA_sign_masked.asm](files/RSA_sign_masked.asm)
[files/assembly.py](files/assembly.py)
[files/crypto_accelerator.py](files/crypto_accelerator.py)
[files/machine.py](files/machine.py)
[files/machine_faulted.py](files/machine_faulted.py)

-----------

## Installation manuel
Vous n'utilisez pas l'application **les CTFs de Cyrhades** ? C'est dommage !
Mais voici comment installer ce CTF manuellement :

> git clone https://github.com/Hack-Oeil/fcsc2026-hardware-ceci-n-est-pas-une-bellcore-2.git

> cd fcsc2026-hardware-ceci-n-est-pas-une-bellcore-2

> docker compose -f docker-compose-default.yml up

-----------

## Sur le site officiel hackropole.fr
> https://hackropole.fr/fr/challenges/hardware/fcsc2026-hardware-ceci-n-est-pas-une-bellcore-2/
