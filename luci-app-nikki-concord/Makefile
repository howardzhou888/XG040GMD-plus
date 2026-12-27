#
# Copyright (C) 2026 howardzhou888
#
# Binary wrapper: installs the prebuilt Nikki Concord package
# (Nikki LuCI service + Rust Concord core + Zashboard dashboard)
# from user-7392/nikki-concord releases into the firmware.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-nikki-concord
PKG_VERSION:=0.1.0
PKG_RELEASE:=54

PKG_SOURCE:=luci-app-nikki-concord-0.1.0-r54_aarch64_cortex-a53.ipk
PKG_SOURCE_URL:=https://github.com/user-7392/nikki-concord/releases/download/v0.1.0-r54
PKG_HASH:=516676c39d9479a79dab1aa566950137b6e38279b2d1ba95d3a8dc71658dfcde

PKG_MAINTAINER:=howardzhou888
PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

define Package/luci-app-nikki-concord
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=Nikki Concord - LuCI service with the Concord core
  URL:=https://github.com/user-7392/nikki-concord
  DEPENDS:=@aarch64 +luci-base +rpcd-mod-ucode +ucode-mod-uci \
           +ca-bundle +curl +yq +ip-full +jsonfilter \
           +firewall4 +nftables-json \
           +kmod-inet-diag +kmod-nft-socket +kmod-nft-tproxy \
           +kmod-tun +kmod-dummy
  PKGARCH:=aarch64_cortex-a53
endef

define Package/luci-app-nikki-concord/description
  Experimental port of OpenWrt Nikki (service scripts and LuCI) running the
  Rust-written Concord network core, with the Zashboard web dashboard bundled.
  Installed from the upstream prebuilt aarch64_cortex-a53 package.
endef

define Package/luci-app-nikki-concord/conffiles
/etc/config/nikkic
/etc/nikkic/mixin.yaml
/etc/nikkic/profiles/default.yaml
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/luci-app-nikki-concord/install
	tar -xzf $(PKG_BUILD_DIR)/data.tar.gz -C $(1)
	# Mutual exclusion: honk and nikki are both transparent proxies with DNS
	# hijacking - running both at once corrupts each other's routing rules.
	# Stop honk before the Concord core starts.
	sed -i 's|^start_service() {|start_service() {\n\t/etc/init.d/honk stop >/dev/null 2>\&1 \|\| true|' \
		$(1)/etc/init.d/nikkic
	# Pre-seed the GeoIP MMDB: concord fetches it from GitHub on first start,
	# which times out without connectivity and leaves the core degraded
	# (TUN never comes online). Shipping it makes the service work out of the box.
	$(INSTALL_DIR) $(1)/etc/nikkic/run/core
	$(INSTALL_DATA) ./Country.mmdb $(1)/etc/nikkic/run/core/Country.mmdb
	# Fixed external-controller API secret (admin) so the Zashboard jump from
	# LuCI (?secret=admin) logs in automatically; init='0' keeps first-boot.sh
	# from regenerating a random secret on first boot.
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/99-nikki-admin $(1)/etc/uci-defaults/99-nikki-admin
endef

$(eval $(call BuildPackage,luci-app-nikki-concord))
