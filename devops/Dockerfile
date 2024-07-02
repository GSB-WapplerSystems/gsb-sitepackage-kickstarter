# Copyright (C) 2024 Bundesrepublik Deutschland, vertreten durch das BMI/ITZBund. Author: Kai Ole Hartwig
#
# This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public
# License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later
# version.
#
# This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied
# warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License along with this program; if not, write to the Free
# Software Foundation, 51 Franklin Street, Fifth Floor, Boston, MA 02110-1301, USA.
FROM registry.gsb-itzbund.de/gsb11/devops/images/gsb/base:1.1.7@sha256:81ef940676125c95b6a2031cfb82ec50c6b0d15383c96fff48d67688ca047a84

ARG BUILD_VERSION
ARG BUILD_DATE

LABEL org.opencontainers.image.base.name="registry.gsb-itzbund.de/gsb11/devops/images/gsb/base:1.1.0"
LABEL org.opencontainers.created="$BUILD_DATE"
LABEL org.opencontainers.description="HTTPD Container GSB 11 (PHP 8.2 / Apache 2)"
LABEL org.opencontainers.image.documentation="https://git.gsb-itzbund.de/gsb11/devops/images/gsb/gsb11"
LABEL org.opencontainers.image.licenses="GPL-3.0 or later"
LABEL org.opencontainers.image.source="https://git.gsb-itzbund.de/gsb11/devops/images/gsb/gsb11"
LABEL org.opencontainers.image.title="HTTPD Container GSB 11 (PHP 8.2 / Apache 2)"
LABEL org.opencontainers.image.url="registry.gsb-itzbund.de/gsb11/devops/images/gsb/gsb11:${BUILD_VERSION}"
LABEL org.opencontainers.image.vendor="ITZBund - GSB 11"
LABEL org.opencontainers.image.version="$BUILD_VERSION"
LABEL org.opencontainers.image.authors="Kai Ole Hartwig for GSB 11"

COPY --chown=apache:apache ./ /app
