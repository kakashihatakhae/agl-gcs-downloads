# AGL Planner 0.8.0-internal.46 — Windows x64

Windows 10/11 x64 နှင့် .NET Framework 4.7.2 သို့မဟုတ် ပိုသစ်သော version လိုအပ်ပါတယ်။

## Install လုပ်ပုံ

[Windows Setup.exe ရယူရန်](https://github.com/kakashihatakhae/agl-gcs-downloads/releases/download/v0.8.0-internal.46/AGL-Planner-0.8.0-internal.46-Windows-x64-Setup.exe) · [Portable ZIP](https://github.com/kakashihatakhae/agl-gcs-downloads/releases/download/v0.8.0-internal.46/AGL-Planner-0.8.0-internal.46-Windows-x64.zip)

1. လက်ရှိ mission နဲ့ flight record တွေကို သိမ်းပြီး AGL Planner ပိတ်ပါ။
2. Setup.exe ကို ဖွင့်ပြီး install သို့မဟုတ် update လုပ်ပါ။
3. Start Menu ကနေ AGL Planner ဖွင့်ပြီး **INFO** မှာ `0.8.0-internal.46` ပေါ်တာကို စစ်ပါ။

Portable ZIP သုံးရင် folder အသစ်ထဲ ဖိုင်အားလုံးဖြည်ပြီး `AGL-Planner-Windows-x64/AGL Planner.exe` ကို ဖွင့်ပါ။

## [0.8.0-internal.46] - 2026-12-28

- FLY dashboard မှာ Roll နဲ့ Pitch ပါဝင်တဲ့ telemetry ကတ် ၁၅ ခုကို ပြထားပါတယ်။
- မြေပုံမှာ လေယာဉ်တွေကို SYS ID နဲ့ အရောင်ခွဲထားပါတယ်။ လေယာဉ်ကို နှိပ်ပြီး ရွေးနိုင်သလို ကျန်လေယာဉ်တွေရဲ့ လမ်းကြောင်းကိုလည်း အရောင်ဖျော့ဖျော့နဲ့ မြင်ရပါတယ်။
- **FLY → Layers ဘယ်ဘက်ရှိ Fleet Manager** မှာ လေယာဉ်တစ်စီးချင်းစီရဲ့ mission၊ နောက်ဆုံး waypoint အထိ ကျန်ချိန်နဲ့ စုစုပေါင်းခန့်မှန်းချိန်ကို ကြည့်နိုင်ပါတယ်။ Fleet missions မှာ ArduPlane ကို မူလရွေးချယ်ထားပြီး တစ်စီးစီအတွက် waypoint ဖိုင် သီးသန့်သတ်မှတ်နိုင်ပါတယ်။
- **Start Mission၊ RTL၊ Land** ကို တစ်စီးချင်း အသုံးပြုနိုင်ပါတယ်။ မြေပြင်အခြေအနေ အချက်အလက် မရသေးရင် ထပ်တောင်းပြီး စတင်မရတဲ့အကြောင်းရင်းကို ပြပါတယ်။

**SITL မှာ အရင်စမ်းပါ။** Start Mission ကို အတည်ပြုရင် arm လုပ်ပြီး AUTO ပြောင်းတာကြောင့် မော်တာ ချက်ချင်းလည်နိုင်ပါတယ်။ Force arm ကို AGL မှာ မှတ်ပုံတင်ထားတဲ့ SITL အတွက်သာ သုံးပါတယ်။ လေယာဉ်အစစ်မှာ ပုံမှန် pre-arm စစ်ဆေးမှုတွေ ဆက်ရှိပါတယ်။ အလိုအလျောက် တိုက်မိမှုရှောင်စနစ် မပါပါ။ Windows SITL နဲ့ လေယာဉ်အစစ်မှာ ပျံသန်းမှုအစအဆုံး မစမ်းရသေးပါ။

