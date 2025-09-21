include $(TOPDIR)/rules.mk
PKG_NAME:=message
PKG_VERSION:=1.0
PKG_RELEASE:=1
include $(INCLUDE_DIR)/package.mk

define Package/message
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Simple Message Program
endef

define Package/message/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/message $(1)/usr/bin/message
endef

$(eval $(call BuildPackage,message))
