Welcome share your usage for other people's reference!    

| Example | Used Features | Comment |
| ------- | ------------- | ------- |
| [wangyoucao577/vt2geojson](https://github.com/wangyoucao577/vt2geojson/blob/master/.github/workflows/release.yml) | `build_flags`,`ldflags` | |
| [Telenav/osrm-backend](https://github.com/Telenav/osrm-backend/blob/master/.github/workflows/release-go-cmd-osrm-files-extractor.yml) | `binary_name`,`ldflags` ||
| [BenjaminNavarro/docker-manager](https://github.com/BenjaminNavarro/docker-manager/blob/master/.github/workflows/release.yml) | `goversion`,`pre_command` | |
| [beefsack/webify](https://github.com/beefsack/webify/blob/master/.github/workflows/release.yml) | `extra_files` ||
| [ohermosa/gorkscrew](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/go_build.yml) |`goversion`,`pre_command`,`ldflags`|Especially, this repo piped [create release](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/new_release.yml) and [publish binaries](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/go_build.yml), i.e., use the [create release](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/new_release.yml)'s result event to trigger the [publish binaries](https://github.com/ohermosa/gorkscrew/blob/master/.github/workflows/go_build.yml) workflow, interesting idea! |
| [libsgh/PanIndex](https://github.com/libsgh/PanIndex/blob/master/.github/workflows/upload-to-release.yml) |`goversion`,`md5sum`,`binary_name`,<br>`pre_command`,`build_command`,`extra_files` |Uses [packr2](https://github.com/gobuffalo/packr/tree/master/v2)(`packr2 build`) instead of `go build`.|
| [1efty/semtag](https://github.com/1efty/semtag/blob/master/.github/workflows/release.yaml) |`goversion`,`binary_name`,`extra_files`,`sha256sum` | |
| [chrislusf/seaweedfs](https://github.com/chrislusf/seaweedfs/blob/master/.github/workflows/release.yml) |`release_tag`, `overwrite`, `build_flags`, `ldflags`, `project_path`, `binary_name` |Publish binaries to specific release page per `push` event. |