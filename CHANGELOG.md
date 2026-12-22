# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## Unreleased
### Fixed
- Fix static content deployment on Mage-OS 3.0.0+ and Magento 2.4.9+, which failed on the empty Magento_Contact LESS file

## 1.2.1
## Fixed
- Downgrade UIkit to 3.23.7 due to incompatibility with wikimedia lessc

## 1.2
## Fixed
- Fix less compilation for 1.0.6 version (~ 2.4.7) and newer versions supporting wikimedia lessc ( ~ 2.4.8 ) for client-side frontend developer mode compilation also

## 1.1
## Fixed
- Fix less compilation for 1.0.6 version (~ 2.4.7) and newer versions supporting wikimedia lessc ( ~ 2.4.8 )

## 1.0.6
### Fixed
- Fix compatibility issue with Mage-OS 1.3.0 and more recent versions due to wikimedia less compiler core dependency inclusion

## 1.0.5
### Updated
- Fix uikit_whitelist.xml compilation on base module, update base module version to 1.5.0

## 1.0.4
### Updated
- Fix uikit_whitelist.xml compilation on base module

## 1.0.3
### Updated
- Avoid usage of uikit_whitelist.xml for themes using UIkit

## 1.0.2
### Updated
- Fix font preloading, fix UIkitIcons js loading, js components added for CSS PostProcessor analysis

## 1.0.1
### Updated
- Rename folder for dependency module renamed previously

## 1.0.0
### Added
- First Commit
