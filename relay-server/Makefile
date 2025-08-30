CURDIR  := $(shell pwd)
VERSION := latest

.PHONY: build
build:
	cd $(CURDIR); go mod tidy
	cd $(CURDIR); go build -o kubedig-relay-server main.go

.PHONY: run
run: $(CURDIR)/kubedig-relay-server
	cd $(CURDIR); ./kubedig-relay-server

.PHONY: build-image
build-image:
	docker images | grep kubedig-relay-server | awk '{print $$3}' | xargs -I {} docker rmi {}
	cd $(CURDIR); docker build -t kubedig/kubedig-relay-server:$(VERSION) .

.PHONY: push-image
push-image:
	cd $(CURDIR); docker push kubedig/kubedig-relay-server:$(VERSION)

.PHONY: clean
clean:
	cd $(CURDIR); sudo rm -f kubedig-relay-server

.PHONY: gofmt
gofmt:
	cd $(CURDIR); gofmt -s -d $(shell find . -type f -name '*.go' -print)

.PHONY: golint
golint:
ifeq (, $(shell which golint))
	@{ \
	set -e ;\
	GOLINT_TMP_DIR=$$(mktemp -d) ;\
	cd $$GOLINT_TMP_DIR ;\
	go mod init tmp ;\
	go get -u golang.org/x/lint/golint ;\
	rm -rf $$GOLINT_TMP_DIR ;\
	}
endif
	cd $(CURDIR); golint ./...

.PHONY: gosec
gosec:
ifeq (, $(shell which gosec))
	@{ \
	go install github.com/securego/gosec/v2/cmd/gosec@latest;\
	}
endif
	cd $(CURDIR); gosec -exclude=G402,G304 ./...
