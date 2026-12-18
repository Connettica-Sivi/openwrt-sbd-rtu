include $(TOPDIR)/rules.mk
 
PKG_NAME:=sdb
PKG_RELEASE:=1
 
PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL=git@github.com:Connettica-Sivi/student_database.git
PKG_SOURCE_DATE:=2026-12-18-1
PKG_SOURCE_VERSION:=e194f03f6d51b3b7e56a354ca69396706e5bc317
PKG_MIRROR_HASH:=skip
 
PKG_MAINTAINER:=Alessio Siviglia <a.siviglia04@gmail.com>
 
include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  SECTION:=RTU
  CATEGORY:=RTU
  DEPENDS:=
  TITLE:=Simple student database app
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/bin
	$(CP) $(PKG_BUILD_DIR)/sdb $(1)/bin/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))