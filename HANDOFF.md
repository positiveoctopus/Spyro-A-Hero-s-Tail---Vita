# Handoff
Read `spyro/README.md` first: state, what is unverified, next steps. The owner has a `.xiso` of their own copy.
This repository is public: never put the image, `default.xbe`, translated code, shaders or a VPK in it or in a release.
All Spyro work is committed here, on `main`, and always after a VPK is sent to the owner. The port was moved here from PMW2-vita.
Spyro (Europe): the Vita VPK (`spyro/vita/`, on the runtime of fifa-street-2-xbox-vita) runs in Vita3K through title, menu, save and the
first level's cutscene; the same code runs on Linux with OpenGL (`spyro/vita/pc/`). Commands in `spyro/README.md`. The first VPK also plays on the
owner's console (2026-12-28, four tests): 30-40 fps, 23 in the slowest place, where the pushbuffer thread is the limit, not the chip. The
owner confirmed in the fourth test that the 360 degree turn is gone; the gain of the remembered alpha analysis is not measured there yet.
Its log: the heavy places are now limited by the chip (28-29 fps). The fifth VPK (2027-01-02, not tried on the console yet) saves two full
screen loads, turns dynamic width on and corrects the game's time step; ask for its boot.log ([TIME], [GPU] dynamic resolution, [FPS]).
Since 2026-12-28 it has 19 native functions (`spyro/vita/src/native.c`), LTO and a profile (`spyro/vita/pgo/`). After touching native.c run
`spyro/vita/pc/check_native.sh` and `spyro/vita/pc/arm/test.sh`.
