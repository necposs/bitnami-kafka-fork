REPO := kafka
TAG := 4.3.2

include ../Makefile.common

KAFKA_TARBALL=kafka_2.13-$(TAG).tgz
KAFKA_MIRROR_URL=https://www.apache.org/dyn/closer.cgi?filename=/kafka/$(TAG)/$(KAFKA_TARBALL)&action=download
KAFKA_ARCHIVE_URL=https://archive.apache.org/dist/kafka/$(TAG)/$(KAFKA_TARBALL)
KAFKA_CHECKSUM_URL=https://archive.apache.org/dist/kafka/$(TAG)/$(KAFKA_TARBALL).sha512

# Remove a partially downloaded / unverified tarball on failure
.DELETE_ON_ERROR:

# The tarball is downloaded and verified here, then COPYed by the Dockerfile
image: download

download: $(KAFKA_TARBALL)

# The .sha512 file is in "gpg --print-md" format, so convert it for sha512sum
$(KAFKA_TARBALL):
	curl -fSL -o $@ "$(KAFKA_MIRROR_URL)" || curl -fSL -o $@ "$(KAFKA_ARCHIVE_URL)"
	curl -fSL -o $@.sha512 "$(KAFKA_CHECKSUM_URL)"
	echo "$$(sed 's/^.*://' $@.sha512 | tr -d ' \r\n' | tr 'A-F' 'a-f')  $@" | sha512sum -c

clean:
	-/bin/rm -f $(KAFKA_TARBALL) $(KAFKA_TARBALL).sha512
