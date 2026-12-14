# COPR "make srpm" entry point. COPR runs, from the package subdirectory
# (howdy/fedora) inside a mock chroot with network access:
#
#     make -f <repo>/.copr/Makefile srpm outdir="<outdir>" spec="<spec>"
#
# Everything real happens in howdy/fedora/make-srpm.sh so CI can run the
# same script. See howdy/fedora/README.md.
spec   ?= howdy.spec
outdir ?= $(CURDIR)
ROOT   := $(shell git rev-parse --show-toplevel)

srpm:
	dnf -y install git rpm-build rpmdevtools
	$(ROOT)/howdy/fedora/make-srpm.sh "$(spec)" "$(outdir)"
