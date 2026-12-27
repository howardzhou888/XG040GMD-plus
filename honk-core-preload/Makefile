#
# Copyright (C) 2026 howardzhou888
#
# Preloads the honk-core binary into the firmware. The binary itself is
# downloaded at build time by the CI workflow (latest honk "full" variant,
# which includes the embedded doona UI required by the stock config.dae
# "ui: embedded" setting) and dropped into files/usr/bin/honk-core.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=honk-core-preload
# Replaced by the CI workflow with the actual honk-core release tag.
PKG_VERSION:=0.0.0-buildtime
PKG_RELEASE:=1

PKG_MAINTAINER:=howardzhou888
PKG_LICENSE:=GPL-3.0-only

include $(INCLUDE_DIR)/package.mk

define Package/honk-core-preload
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Web Servers/Proxies
  TITLE:=Preloaded honk-core engine (full variant, bundled at build time)
  URL:=https://github.com/daeuniverse/honk
  DEPENDS:=+honk
  PKGARCH:=aarch64_cortex-a53
endef

define Package/honk-core-preload/description
  Ships the daeuniverse honk-core binary inside the firmware so LuCI shows a
  real version instead of not-installed and the proxy works out of the box.
  The full variant is required by the stock config.dae (ui: embedded);
  LuCI "Check for updates" can still upgrade it online via honk-install.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/honk-core-preload/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/usr/bin/honk-core $(1)/usr/bin/honk-core
	$(LN) honk-core $(1)/usr/bin/honk
endef

$(eval $(call BuildPackage,honk-core-preload))
