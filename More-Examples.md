Welcome share your usage for other people's reference!    

| Example | Used Features | Comment |
| ------- | ------------- | ------- |
| [wangyoucao577/vt2geojson](https://github.com/wangyoucao577/vt2geojson/blob/master/.github/workflows/release.yml) | `build_flags`,`ldflags` | |
| [Telenav/osrm-backend](https://github.com/Telenav/osrm-backend/blob/master/.github/workflows/release-go-cmd-osrm-files-extractor.yml) | `binary_name`,`ldflags` ||
| [BenjaminNavarro/docker-manager](https://github.com/BenjaminNavarro/docker-manager/blob/master/.github/workflows/release.yml) | `goversion`,`pre_command` | |
| [beefsack/webify](https://github.com/beefsack/webify/blob/master/.github/workflows/release.yml) | `extra_files` ||
| [ohermosa/gorkscrew](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/go_build.yml) |`goversion`,`pre_command`,`ldflags`|Especially, this repo piped [create release](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/new_release.yml) and [publish binaries](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/go_build.yml), i.e., use the [create release](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/new_release.yml)'s result event to trigger the [publish binaries](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/go_build.yml) workflow, interesting idea! |
| [chrislusf/seaweedfs](https://github.com/chrislusf/seaweedfs/blob/master/.github/workflows/binaries_dev.yml) |`release_tag`, `overwrite`, `build_flags`, `ldflags`, `project_path`, `binary_name` |Publish binaries to specific release page per `push` event. |
| [asmaloney/gactar](https://github.com/asmaloney/gactar) | `extra_files`, `asset_name`, `build_flags`, `ldflags` | Change `asset_name` of only one item in matrix | 
| [qrtt1/helm-values](https://github.com/qrtt1/helm-values/blob/master/.github/workflows/release.yml) | `make`, `build_flags`, `binary_name`, `ldflags`, `extra_files` | |