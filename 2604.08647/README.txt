Isolated pair14 Milky Way analogue | Radial profiles
===================================================
Zeng et al. (2026), https://arxiv.org/abs/2604.08647 (Sec. III, Table 2)
param.txt-sidm-big is the s1 dark-matter-only (DMO) example.

License and citation
--------------------
The simulation data in this repository are released under the
Creative Commons Attribution 4.0 International License (CC BY 4.0):
https://creativecommons.org/licenses/by/4.0/

If you use these data in your research, please cite:

Zeng et al. (2026), Bypassed core formation in Milky Way-mass
self-interacting dark matter halos: Implications for the local group
past-pericenter scenario, Physical Review D 114, 083056.
arXiv:2604.08647
https://doi.org/10.1103/4fjp-82qg


Runs and times
--------------
<model>/<run>/AHFout/<n>-isoprofile    (snapshots n = 0-56)

Model      cdm    s1    s3    s10
sigma/m      0     1     3     10    cm^2/g (constant)

Run                       Initial stellar mass    Initial 3D half-mass radius
pair14-iso                8.93e9 Msun (fiducial)   2.5 kpc
pair14-iso-1thirdstars    1/3 of fiducial          2.5 kpc
pair14-iso-2thirdstars    2/3 of fiducial          2.5 kpc
pair14-iso-extenstar      8.93e9 Msun             20.0 kpc
pair14-iso-dmo-regenic    0 (DMO)                  N/A

Line n+1 of 42-output_timelist gives the scheduled time t[n]. Spacing varies.
The paper uses nominal times of 7-15 Gyr. One AREPO time unit is 0.977792 Gyr.
Elapsed time since snapshot 0 = (t[n] - t[0]) * 0.977792 Gyr.

Profile columns
---------------
Whitespace-separated, no header, one row per spherical shell. All profiles
use the initial halo's fixed centre (10000, 10000, 10000) kpc and velocity
(0, 0, 0) km/s.

Stars          Dark matter   Unit         Quantity
1  rstar       5  rdm        kpc          Shell centre
2  rhostar     6  rhodm      Msun/kpc^3   Mean density in the shell
3  mstar       7  mdm        Msun         Enclosed mass at the outer edge
4  vdispstar   8  vdispdm    km/s         Radial velocity dispersion in the shell

DMO files have nan in columns 1-4. Empty shells have zero density and
nan velocity dispersion.

Use the shell outer radii for columns 3 and 7. The first shell starts at
zero and uses its midpoint as the centre. Later centres are geometric means
of the edges. In NumPy, the outer radii in kpc are

    pair14-iso-extenstar    np.geomspace(0.4, 200.0, 25)
    All other runs          np.geomspace(0.5, 200.0, 20)

Scattering switch-off
---------------------
Only s10/pair14-iso reached the threshold, between snapshots 43 and 44.
Snapshot 43 is the last pre-switch output. The files include later outputs.

The simulation tracks rho_cen50, the mean density of the 50 densest DM
particles, at each timestep. Scattering stops at five times its initial
value. The innermost shell density in column 6 is highly correlated with this value, but cannot directly give the switch time.

Only the softenings for types 1 (DM) and 3 (stars) were used, except in
s10/pair14-iso, where DM switches to type 4 after scattering stops.
