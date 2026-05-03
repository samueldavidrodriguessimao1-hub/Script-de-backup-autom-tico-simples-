# Script-de-backup-autom-tico-simples-
import shutil

def fazer_backup(origem, destino):
    try:
        shutil.copy(origem, destino)
        print("Backup realizado com sucesso!")
    except Exception as e:
        print("Erro no backup:", e)

# Exemplo
fazer_backup("arquivo.txt", "backup_arquivo.txt")
