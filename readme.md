# Monitoreo de Seguridad 1.0 

```
#!/bin/bash

LOG="$HOME/monitor_servidor.log"

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
CYAN='\033[0;36m'
NC='\033[0m'

# ==========================================
# BARRA DE PROGRESO
# ==========================================

barra() {

    local porcentaje=$1

    if [ "$porcentaje" -gt 100 ]; then
        porcentaje=100
    fi

    local llenos=$((porcentaje / 5))
    local vacios=$((20 - llenos))

    printf "["

    for ((i=0;i<llenos;i++))
    do
        printf "█"
    done

    for ((i=0;i<vacios;i++))
    do
        printf "░"
    done

    printf "] %s%%" "$porcentaje"
}

# ==========================================
# DASHBOARD PRINCIPAL
# ==========================================

dashboard() {

    clear

    CPU=$(top -bn1 | grep "Cpu(s)" | awk '{print int($2+$4)}')
    RAM=$(free | awk '/Mem:/ {printf("%.0f"), $3/$2 * 100}')
    DISCO=$(df / | awk 'NR==2 {gsub("%",""); print $5}')

    echo -e "${CYAN}"
    echo "╔══════════════════════════════════════════════╗"
    echo "║      CENTRO DE MONITOREO DEL SERVIDOR       ║"
    echo "╚══════════════════════════════════════════════╝"
    echo -e "${NC}"

    echo "Servidor : $(hostname)"
    echo "IP       : $(hostname -I | awk '{print $1}')"
    echo "Fecha    : $(date '+%d/%m/%Y %H:%M:%S')"
    echo "Uptime   : $(uptime -p)"
    echo

    printf "CPU    "
    barra "$CPU"
    echo

    printf "RAM    "
    barra "$RAM"
    echo

    printf "DISCO  "
    barra "$DISCO"
    echo

    echo
}

# ==========================================
# MENÚ
# ==========================================

menu() {

    echo "════════════════ MENÚ ════════════════"
    echo
    echo "1. Estado general"
    echo "2. Procesos críticos"
    echo "3. Diagnosticar PID"
    echo "4. Finalizar proceso"
    echo "5. Árbol de procesos"
    echo "6. Ver log"
    echo "0. Salir"
    echo

    read -p "Seleccione una opción: " OPCION
}

# ==========================================
# ESTADO GENERAL
# ==========================================

estado_general() {

    clear

    echo "========== ESTADO GENERAL =========="
    echo

    echo "CPU"
    top -bn1 | head -5

    echo
    echo "MEMORIA"
    free -h

    echo
    echo "DISCO"
    df -h /

    echo
    read -p "Presione ENTER para continuar..."
}

# ==========================================
# PROCESOS CRÍTICOS
# ==========================================

procesos_criticos() {

    clear

    echo "========== PROCESOS CRÍTICOS =========="
    echo

    printf "%-8s %-12s %-8s %-8s %-20s\n" \
    "PID" "USUARIO" "CPU%" "RAM%" "PROCESO"

    echo "------------------------------------------------------------"

    ps -eo pid,user,%cpu,%mem,comm --sort=-%cpu | awk '
    NR>1 && $3>80 {
        printf "%-8s %-12s %-8s %-8s %-20s\n",
        $1,$2,$3,$4,$5
    }'

    echo
    read -p "Presione ENTER para continuar..."
}

# ==========================================
# DIAGNOSTICAR PID
# ==========================================

diagnosticar_pid() {

    clear

    read -p "Ingrese PID: " PID

    if ps -p "$PID" > /dev/null 2>&1
    then

        echo
        echo "========== INFORMACIÓN DEL PROCESO =========="
        echo

        ps -fp "$PID"

        echo
        echo "========== ÁRBOL DE PADRES =========="
        echo

        if command -v pstree >/dev/null 2>&1
        then
            pstree -sp "$PID"
        else
            echo "pstree no está instalado."
            echo "Ejecute: sudo apt install psmisc"
        fi

    else

        echo
        echo "PID no encontrado."

    fi

    echo
    read -p "Presione ENTER para continuar..."
}

# ==========================================
# FINALIZAR PROCESO
# ==========================================

finalizar_proceso() {

    clear

    read -p "Ingrese PID a eliminar: " PID

    if ! ps -p "$PID" > /dev/null 2>&1
    then
        echo
        echo "PID no encontrado."
        read -p "Presione ENTER..."
        return
    fi

    echo
    ps -fp "$PID"

    echo
    read -p "¿Confirmar eliminación? (s/n): " RESP

    if [[ "$RESP" =~ ^[Ss]$ ]]
    then

        kill -15 "$PID"

        sleep 2

        if ps -p "$PID" > /dev/null 2>&1
        then
            kill -9 "$PID"
        fi

        echo "$(date '+%Y-%m-%d %H:%M:%S') | PID ELIMINADO | $PID" >> "$LOG"

        echo
        echo "Proceso eliminado."
    else
        echo
        echo "Operación cancelada."
    fi

    echo
    read -p "Presione ENTER para continuar..."
}

# ==========================================
# ÁRBOL DE PROCESOS
# ==========================================

arbol_procesos() {

    clear

    if command -v pstree >/dev/null 2>&1
    then
        pstree -p
    else
        echo "pstree no está instalado."
        echo "Ejecute: sudo apt install psmisc"
    fi

    echo
    read -p "Presione ENTER para continuar..."
}

# ==========================================
# VER LOG
# ==========================================

ver_log() {

    clear

    echo "========== LOG DEL SISTEMA =========="
    echo

    if [ -f "$LOG" ]
    then
        tail -20 "$LOG"
    else
        echo "No existe el archivo de log."
    fi

    echo
    read -p "Presione ENTER para continuar..."
}

# ==========================================
# BUCLE PRINCIPAL
# ==========================================

while true
do

    dashboard
    menu

    case $OPCION in

        1)
            estado_general
            ;;

        2)
            procesos_criticos
            ;;

        3)
            diagnosticar_pid
            ;;

        4)
            finalizar_proceso
            ;;

        5)
            arbol_procesos
            ;;

        6)
            ver_log
            ;;

        0)
            clear
            echo "Saliendo..."
            exit 0
            ;;

        *)
            echo
            echo "Opción inválida."
            sleep 2
            ;;

    esac

done
```
