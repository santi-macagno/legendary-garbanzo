cmake_minimum_required(VERSION 3.20)

# 1. Configuración de Compilación Cruzada
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)

project(proyecto_2_ejemplo C ASM)

set(CMAKE_C_STANDARD 11)

# 2. Rutas del Toolchain
set(TOOLCHAIN_PATH "/usr/local/mcuxpressoide/ide/tools/bin")
set(CMAKE_C_COMPILER "${TOOLCHAIN_PATH}/arm-none-eabi-gcc")
set(CMAKE_ASM_COMPILER "${TOOLCHAIN_PATH}/arm-none-eabi-gcc")
set(CMAKE_OBJCOPY "${TOOLCHAIN_PATH}/arm-none-eabi-objcopy")

# 3. Flags para el LPC176x
set(MCU_FLAGS "-mcpu=cortex-m3 -mthumb -mfloat-abi=soft -D__LPC17XX__ -DCORE_M3")
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${MCU_FLAGS} -O0 -g3 -Wall -ffunction-sections -fdata-sections")
set(CMAKE_ASM_FLAGS "${CMAKE_ASM_FLAGS} ${MCU_FLAGS} -g3")

# 4. Includes
include_directories(inc)
include_directories(../CMSISv2p00_LPC17xx/inc)

# 5. DEFINIR EL TARGET (Esto debe ir ANTES de set_target_properties)
add_executable(${PROJECT_NAME}
        src/cr_startup_lpc175x_6x.c
        src/crp.c
        src/proyecto-2-ejemplo.c
        ../CMSISv2p00_LPC17xx/src/system_LPC17xx.c
        ../CMSISv2p00_LPC17xx/src/core_cm3.c
)

# 6. CONFIGURACIÓN DEL LINKER (Ahora que el target existe)
set(LINKER_FOLDER "${CMAKE_CURRENT_SOURCE_DIR}/Debug")
set(LINKER_SCRIPT "${LINKER_FOLDER}/proyecto-2-ejemplo_Debug.ld")

set_target_properties(${PROJECT_NAME} PROPERTIES
        LINK_FLAGS "-T${LINKER_SCRIPT} -L${LINKER_FOLDER} -specs=nosys.specs -nostdlib -Xlinker --gc-sections"
)

# 7. Generar binario
add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
        COMMAND ${CMAKE_OBJCOPY} -O binary ${PROJECT_NAME} ${PROJECT_NAME}.bin
        COMMENT "Generando archivo binario para la placa..."
)