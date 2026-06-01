# monitoramento-reservatorio
Sistema simples de monitoramento de reservatório de água desenvolvido em Python, utilizando a biblioteca Colorama para exibir alertas coloridos conforme o nível da água.
from colorama import init, Fore, Style

init(autoreset=True)

niveis = [
    "Nível 1 - Muito baixo (Crítico)",
    "Nível 2 - Baixo",
    "Nível 3 - Médio",
    "Nível 4 - Alto",
    "Nível 5 - Muito alto (Alerta)"
]

def definir_cor(nivel):
    if nivel == 1:
        return Fore.RED
    elif nivel == 2:
        return Fore.YELLOW
    elif nivel == 3:
        return Fore.GREEN
    elif nivel == 4:
        return Fore.CYAN
    elif nivel == 5:
        return Fore.BLUE

print("=== MONITORAMENTO DO RESERVATÓRIO ===\n")

for i, mensagem in enumerate(niveis, start=1):
    print(definir_cor(i) + mensagem)

print(Style.RESET_ALL)
