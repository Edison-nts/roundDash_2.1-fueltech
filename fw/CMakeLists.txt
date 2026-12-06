cmake_minimum_required(VERSION 3.22)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)

# Compilar apenas o main e aquilo de que ele depende.
idf_build_set_property(MINIMAL_BUILD ON)

# Cada tarefa é um componente separado em tasks/<nome>/, o código comum fica em common/<nome>/.
# O diretório-contêiner inclui automaticamente todos os componentes dentro dele.
set(EXTRA_COMPONENT_DIRS
    tasks
    common
)

set(SUPPORTED_TARGETS esp32s3)

# Nível inicial de log (veja main.c): um "idf.py build" normal fica em INFO
# para depuração; o build de release tools/build/build.* passa -D RG_LOG_LEVEL=WARN.
if(NOT DEFINED RG_LOG_LEVEL)
    set(RG_LOG_LEVEL "INFO")
endif()
idf_build_set_property(COMPILE_DEFINITIONS "RG_LOG_LEVEL_STR=\"${RG_LOG_LEVEL}\"" APPEND)

# Se a tela tem painel touch: 1 (padrão) ou 0 - "idf.py -D RG_HAS_TOUCH=0 build".
# Sem touch, a placa não o inicializa e não inicia a tarefa de touch; o controle fica
# nos botões. O valor de -D fica no cache do build: para voltar - "idf.py -D RG_HAS_TOUCH=1 reconfigure".
if(NOT DEFINED RG_HAS_TOUCH)
    set(RG_HAS_TOUCH 1)
endif()
idf_build_set_property(COMPILE_DEFINITIONS "RG_HAS_TOUCH=${RG_HAS_TOUCH}" APPEND)

# Linhas de FPS e tempo de renderização no topo da tela: 1 (padrão, para depuração) ou 0 - "idf.py -D RG_UI_SHOW_FPS=0 build".
# O build de release tools/build/build.* passa 0. O valor de -D fica no cache do build.
if(NOT DEFINED RG_UI_SHOW_FPS)
    set(RG_UI_SHOW_FPS 1)
endif()
idf_build_set_property(COMPILE_DEFINITIONS "RG_UI_SHOW_FPS=${RG_UI_SHOW_FPS}" APPEND)

# A versão da aplicação é lida pelo ESP-IDF do version.txt ao lado deste arquivo;
# ele é reescrito por tools/build/build.* (0.<YY>.<MMDD>).
project(roundGauge)

# Duas partições SPIFFS, cada uma a partir de sua própria pasta (docs/fw-design.md §5):
#   www   — interface web de configuração, atualizada por inteiro;
#   media — fundos, ponteiros e outras imagens do painel de instrumentos.
# Ambas são gravadas junto com o firmware: idf.py flash restaura a media para o
# conjunto base da pasta do projeto e apaga os arquivos enviados pela web.
spiffs_create_partition_image(www ./www FLASH_IN_PROJECT)
spiffs_create_partition_image(media ./media FLASH_IN_PROJECT)
