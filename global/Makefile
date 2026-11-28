PARTS := $(wildcard parts/*.md)

all: AGENTS.md CLAUDE.md CODEX.md GEMINI.md PI.md

AGENTS.md: header.md $(PARTS)
	awk 'FNR==1 && NR!=1 {print ""} 1' $^ > $@

CLAUDE.md: header.md header-claude.md $(PARTS)
	awk 'FNR==1 && NR!=1 {print ""} 1' $^ > $@

CODEX.md: header.md header-codex.md $(PARTS)
	awk 'FNR==1 && NR!=1 {print ""} 1' $^ > $@

GEMINI.md: header.md header-gemini.md $(PARTS)
	awk 'FNR==1 && NR!=1 {print ""} 1' $^ > $@

PI.md: header.md header-pi.md $(PARTS)
	awk 'FNR==1 && NR!=1 {print ""} 1' $^ > $@

clean:
	rm -f AGENTS.md CLAUDE.md CODEX.md GEMINI.md PI.md

.PHONY: all clean
