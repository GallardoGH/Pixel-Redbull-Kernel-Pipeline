# Pixel Redbull Kernel Pipeline — NetHunter experiment fork

Fork personal de **[nghminh163/Pixel-Redbull-Kernel-Pipeline](https://github.com/nghminh163/Pixel-Redbull-Kernel-Pipeline)** (créditos y agradecimientos a Nguyễn Hoàng Minh por la pipeline: compila el árbol `android-msm-redbull-4.19-android14` exacto del Pixel 5 `UP1A.231105.001.B2` en GitHub Actions).

## Qué añade este fork

Un workflow nuevo, **`build-kernel-redbull-nethunter.yml`**, que hace el mismo build de la fase 1 del upstream pero aplicando antes los parches de inyección WiFi de Kali NetHunter:

- `nethunter-patches/add-wifi-injection-4.14.patch` — mac80211/cfg80211 (permite cambio de canal con STA activa y no renumerar frames inyectados). Fuente: [tomxi1997/nethunter_docker_kernel_redbull](https://github.com/tomxi1997/nethunter_docker_kernel_redbull) (créditos a tomxi1997; estos parches descienden de la serie histórica de Kali NetHunter).
- `nethunter-patches/add-rtl88xxau-5.6.4.2-drivers.patch` — driver RTL8812AU/8821AU por USB (opcional, input `nethunter_patches=injection+rtl`).
- `ksu=none` por defecto: kernel pelado para root **Magisk** (no KernelSU).

El workflow original del upstream queda intacto.

## Contexto del experimento (verificado 2026-12-11, Pixel 5 redfin, A14 UP1A.231105.001.B2)

- El driver qcacld-3.0 de A14 **ya compila con `FEATURE_MONITOR_MODE_SUPPORT=y`** (`configs/default_defconfig`) y `iw phy` anuncia monitor… pero `iw phy phy0 interface add mon0 type monitor` crea el interfaz como `managed`.
- `insmod wlan.ko con_mode=3` (monitor global Qualcomm) → `icnss: Driver probe failed: -1`: el **firmware WiFi stock de Google rechaza el modo monitor global** (el módulo no llega a registrar phy; recuperable con reboot).
- Hipótesis a probar con este fork: el camino per-vif del host driver (parcheado) + `wlan_hdd_mon_iface_limit` puede esquivar el gate del firmware. Si el firmware dice que no al vdev de monitor, el kernel tampoco podrá — en ese caso el plan B es el RTL8812AU por OTG con este mismo kernel (el parche del driver viene incluido).

## Uso

1. Actions → **Kernel build for redbull device (NetHunter patches)** → Run workflow (`device=redfin`, `android_version=android-msm-redbull-4.19-android14`, `nethunter_patches=injection+rtl`, `ksu=none`).
2. Descargar el artifact `fastboot-nh-...` → `fastboot.zip` (boot.img / vendor_boot.img / dtbo.img).
3. **Probar sin flashear**: `fastboot boot boot.img`. Comprobar:
   ```sh
   adb shell su -c 'iw phy phy0 interface add mon0 type monitor && iw dev mon0 info'   # -> type monitor
   adb shell su -c 'ip link set mon0 up && iw dev mon0 set channel 6 && iw dev mon0 info'
   ```
   Si `type monitor` y el canal se deja puesto → funciona: `fastboot flash boot_a/boot_b`.
4. Si el móvil no arranca: power+vol-down → fastboot → flash del boot stock (o `fastboot --set-active=a/b` al slot original).

## Estado

Experimento personal, sin soporte. Los resultados (funcione o no) se documentarán aquí.

## Licencias

- Kernel AOSP/MSM: GPLv2 (como el upstream).
- Parches: lo que declara el repo de tomxi1997 (sin SPDX definido; derivados de parches de Kali NetHunter).
- Este fork no añade restricciones; mantiene la autoría original visible.
