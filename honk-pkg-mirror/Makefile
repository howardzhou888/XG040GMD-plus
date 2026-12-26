#
# Copyright (C) 2026 howardzhou888
#
# Mirror patch for the daeuniverse package helper (/usr/libexec/daeuniverse-pkg).
# The stock script queries api.github.com directly for honk-core releases,
# which fails behind the GFW (rate-limit 403 / timeouts), so LuCI's
# "Check for updates" can never offer to install/upgrade honk-core.
# This package overwrites the helper with a copy whose GitHub API URL goes
# through gh-proxy.com (validated working), so the in-LuCI online update
# flow discovers and installs honk-core via the bundled honk-install.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=honk-pkg-mirror
PKG_VERSION:=1.0.0
PKG_RELEASE:=1

PKG_MAINTAINER:=howardzhou888
PKG_LICENSE:=GPL-3.0-only

include $(INCLUDE_DIR)/package.mk

define Package/honk-pkg-mirror
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=gh-proxy mirror for the daeuniverse package helper
  DEPENDS:=+luci-app-honk
  PKGARCH:=all
endef

define Package/honk-pkg-mirror/description
  Overwrites /usr/libexec/daeuniverse-pkg with a copy that fetches the
  honk-core release index through gh-proxy.com, making LuCI "Check for
  updates" work without direct GitHub access.
endef

define Build/Prepare
	$(INSTALL_DIR) $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/honk-pkg-mirror/install
	$(INSTALL_DIR) $(1)/usr/libexec
	$(INSTALL_BIN) ./files/daeuniverse-pkg $(1)/usr/libexec/daeuniverse-pkg
endef

$(eval $(call BuildPackage,honk-pkg-mirror))
