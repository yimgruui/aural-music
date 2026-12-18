# Third-party source and decoder replacement

Each release provides the exact `media3-ffmpeg-decoder-<decoder-version>-ffmpeg-source.tar.xz` used for its bundled decoder, its SHA-256, and the license/notice files from the APK. This includes FFmpeg source, the applied LGPL-only patch, Apache-2.0 JNI wrapper, NDK configuration, build script, and `BUILD.txt` instructions for rebuilding and relinking `libffmpegJNI.so` on the supported ABIs.

Each release also provides the exact MPL-2.0 Public Suffix List source used by its OkHttp dependency as `okhttp-<okhttp-version>-public_suffix_list.dat`, together with a SHA-256 file and `okhttp-public-suffix-source-info.txt`. The metadata records the upstream OkHttp tag and commit, source URL, and hashes for both the APK's compressed resource and the reconstructed payload. The release verifier rebuilds that payload from the delivered source and compares it with the bytes inside the APK. For version 4.12.1, the source is from the [OkHttp `parent-4.12.1` tag](https://github.com/square/okhttp/tree/parent-4.12.1).

Download the decoder archive from the **same release** as the APK and verify its `.sha256` before extracting it. Read `ffmpeg-source/BUILD.txt`, `gradle.properties`, the patch, and the release license bundle's `META-INF/media3-ffmpeg-decoder/ffmpeg-build.txt`. Follow those build/relink instructions with the recorded Android NDK version and the ABI you are testing. The APK dynamically loads the resulting `libffmpegJNI.so`; replacing that library does not require the private Aural application source. Retain the expected JNI interface when changing the decoder.

Verify the Public Suffix List `.sha256` file before editing or using that data. Its release metadata names the precise upstream revision and the OkHttp dependency version; the public post-release workflow independently reconstructs and compares the embedded resource.

To test a rebuilt library, work on a copy of the APK. Replace `lib/<abi>/libffmpegJNI.so` in that copy, remove the old JAR signature entries under `META-INF` if present (keep license and notice files), align the APK with Android SDK `zipalign`, then sign it with your own test key using `apksigner`. Verify the new signature before installing on a separate test device/emulator. Android APK v2/v3 signatures are invalidated when the APK contents change.

A self-signed modified APK cannot update an official installation signed with the project's release key. Keep the official app and its data intact, and use an isolated test environment. The project's signing key is not required for rebuilding or personally testing modified third-party libraries and is not distributed.

The rebuilt libraries and their source remain subject to their own licenses. The [binary use terms](LICENSE.md) explicitly preserve the rights required by those licenses, including personal modification and reverse engineering to debug those modifications. The complete private Aural application source is not part of this source delivery.

This product uses code from [FFmpeg](https://ffmpeg.org/) under [LGPL-2.1-or-later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). Its matching source is attached to each [release](https://github.com/yimgruui/aural-music/releases).
