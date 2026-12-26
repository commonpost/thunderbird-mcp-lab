# SPDX-License-Identifier: MIT
# SPDX-FileCopyrightText: 2026 Guillaume Laforest
# ClusterFuzzLite build image: Python fuzzing with atheris. Pinned by digest (Dependabot proposes updates).
FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:6c53ab0a60763cad8ef18ffa800ec052d5418c0321cd7e851ca8e86358bff3b6
COPY . $SRC/thunderbird-mcp-lab
WORKDIR $SRC/thunderbird-mcp-lab
COPY .clusterfuzzlite/build.sh $SRC/
