include $(TOPDIR)/rules.mk
PKG_NAME:=p310-trial
PKG_VERSION:=1
PKG_RELEASE:=1
include $(INCLUDE_DIR)/package.mk

define Package/p310-trial
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Opt-in Crucial P310 NVMe trial
  DEPENDS:=@TARGET_mediatek_filogic +kmod-nvme
endef

define Build/Compile
endef

define Package/p310-trial/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./trial.init $(1)/etc/init.d/p310-trial
endef

$(eval $(call BuildPackage,p310-trial))
