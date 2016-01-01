1. Install [Vapoursynth](https://github.com/vapoursynth/vapoursynth/releases)
2. Make sure zimg is compiled
3. 
```bash
vsprefix=$(cygpath -m "$(echo "$(which vapoursynth.dll)" | sed 's;core64.*;sdk;')")
cd /local64/lib/pkgconfig
```
```bash
curl -L https://github.com/vapoursynth/vapoursynth/raw/master/pc/vapoursynth.pc.in |
sed -e 's;@prefix@;/local64;' \
    -e 's;@exec_prefix@;${prefix};' \
    -e "s;@libdir@;'${vsprefix}/lib64';" \
    -e "s;@includedir@/vapoursynth;'${vsprefix}/include/vapoursynth';" \
    -e 's;@VERSION@;29;' \
    -e '/Libs.private/ d' \
    > vapoursynth.pc
```
```bash
curl -L https://github.com/vapoursynth/vapoursynth/raw/master/pc/vapoursynth-script.pc.in |
sed -e 's;@prefix@;/local64;' \
    -e 's;@exec_prefix@;${prefix};' \
    -e "s;@libdir@;'${vsprefix}/lib64';" \
    -e "s;@includedir@/vapoursynth;'${vsprefix}/include/vapoursynth';" \
    -e 's;@VERSION@;29;' \
    -e '/Requires.private/ d' \
    -e 's;lvapoursynth-script;lvsscript;' \
    -e '/Libs.private/ d' \
    > vapoursynth-script.pc
```