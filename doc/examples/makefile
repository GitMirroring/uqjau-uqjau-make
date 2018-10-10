# Set _29r_dirdefs make macros
TMPF:=$(shell tmpf=$$(mktemp /tmp/ddefs.XXXXXXXXX);_29r_dirdefs-make > $$tmpf;echo $$tmpf)
$(foreach L,$(shell set -- $$(wc -l $(TMPF)); seq $$1),$(eval $(shell sed -ne $(L)p $(TMPF))))
$(shell rm -f $(TMPF))

# define $(blding), $(bltok), $(blding_phony), $(bltok_phony) targets- 2_hours_ago, newer
# Place this stanza after default target, since has *targets*,
$(_29lib)/make_misc.inc :;
include $(_29lib)/make_misc.inc
	# less $_lib/make_misc.inc
