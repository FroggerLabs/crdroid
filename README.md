# manifest

Local manifest for building crDroid 13.x for the Nothing Phone (4a), codename `frogger`. The device is official, so `breakfast frogger` fetches everything from the crDroid organization. This manifest only exists for the remaining `frameworks/av` change ([android_frameworks_av#57](https://github.com/crdroidandroid/android_frameworks_av/pull/57)) and will be removed once it is merged.

```bash
repo init -u https://github.com/crdroidandroid/android.git -b 17.0 --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/frogger.xml https://raw.githubusercontent.com/FroggerLabs/manifest/17.0/frogger.xml
repo sync -c -j8 --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
brunch frogger
```
