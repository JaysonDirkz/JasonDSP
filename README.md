# JasonDSP

Kleine header-only DSP- en besturingshulpjes (C++11), bruikbaar op Daisy (ARM), Arduino (AVR) en de PC.

| Wat | Doet |
|---|---|
| `Change`, `Delta`, `DeltaThreshold` | verandering / verschil t.o.v. de vorige waarde |
| `ChangeDebounce`, `PulseDelay`, `Clock`, `Step` | tijd- en tikgebaseerde logica (tik = bijv. `System::GetNow()`) |
| `Lowpass`, `Slide`, `Average`, `RMS`, `lowpass_int16` | filters en gemiddelden |
| `wrap`, `wrap_max`, `wrap_max_reverse`, `fclamp`, `interpolate` | bereik |
| `atodb`, `dbtoa`, `fastlog2f`, `fastlog10f`, `pow10f`, `mstosamps`, `sampstoms` | omrekenen |
| `Array` | vaste array met veilige toegang via `()` |

## Gebruik (libDaisy-Makefile)

```make
JASONDSP_DIR = ../../JasonDSP
C_INCLUDES += -I$(JASONDSP_DIR)
```

```cpp
#include "JasonDSP.h"
```
