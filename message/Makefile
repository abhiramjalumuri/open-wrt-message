include $(TOPDIR)/rules.mk

PKG_NAME:=message
PKG_VERSION:=1.0
PKG_RELEASE:=1

PKG_BUILD_DIR := $(BUILD_DIR)/$(PKG_NAME)

include $(INCLUDE_DIR)/package.mk

define Package/message
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Simple Message Program
endef

define Package/message/description
  A simple Message program for OpenWrt demo/testing feeds.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Package/message/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/message $(1)/usr/bin/
endef

$(eval $(call BuildPackage,message))
