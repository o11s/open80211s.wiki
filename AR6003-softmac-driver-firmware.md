# The firmware

## Firmware build environment

**TODO: get a tensilica compiler license**

your environment:
<pre>
# Atheros build stuff
export TARGET=AR6003
export AR6002_REV=4
export AR6002_REV4_VER=3
export ATH_BUILD_TYPE=LOCAL_i686
export ATH_BUS_TYPE=SDIO
export FPGA_FLAG=0
export ATH_PLATFORM=LOCAL_i686-SDIO
export WORKAREA=`pwd`

# Set up these environment variables in order to use Tensilica
# tools for Linux with the most recent Venus processor configuration.

XTENSA_CORE=venus

LM_LICENSE_FILE=`/cad/local/bin/flexlm -w tensilica`
XTENSA_PREFER_LICENSE=XT-GENERIC
XTENSA_TOOLS_ROOT=/cad/tensilica/tools/RB-2008.4/XtensaTools
XTENSA_ROOT=/cad/tensilica/chips/venus/RB-2008.4-linux/venus
XTENSA_SYSTEM=$XTENSA_ROOT/config
PATH=$XTENSA_TOOLS_ROOT/bin:$PATH
TARGET=AR6002
AR6002_REV=4

export LM_LICENSE_FILE
export XTENSA_PREFER_LICENSE XTENSA_TOOLS_ROOT XTENSA_ROOT XTENSA_SYSTEM XTENSA_CORE
export PATH
export TARGET AR6002_REV
</pre>
## Firmware source

get it on bluto:
`git clone ssh://bluto.local:/public/scm/git/ath6k_tf.git`


# The driver

get it on bluto:
`git clone ssh://bluto.local:/public/scm/git/ath6k.git`