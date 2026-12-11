[![CircleCI](https://circleci.com/gh/giantswarm/crd-docs-generator/tree/master.svg?style=svg&circle-token=2847f4b99edcb9776cbd8ee622b294eb96bfd55f)](https://circleci.com/gh/giantswarm/crd-docs-generator/tree/master)

# crd-docs-generator

Generates schema reference documentation for Kubernetes Custom Resource Definitions (CRDs).

This tool is built to generate our [Management API CRD schema reference](https://docs.giantswarm.io/reference/platform-api/crd/).

The generated output consists of Markdown files packed with HTML. By itself, this does not provide a fully readable and user-friendly set of documentation pages. Instead it relies on the HUGO website context, as the [giantswarm/docs](https://github.com/giantswarm/docs) repository, to provide an index page and useful styling.

## Assumptions/Prerequisites

This tool relies on:

- CRDs being defined in public source repositories in YAML format.
- CRDs providing an OpenAPIv3 validation schema
  - either in the `.spec.validation` section of a CRD containg only one version
  - or in the `.spec.versions[*].schema` position of a CRD containing multiple versions
- OpenAPIv3 schemas containing `description` attributes for every property.
- The topmost `description` value explaining the CRD itself. (For a CRD containing multiple versions, the first `description` found is used as such.)
- CR examples to be found in the source repository/repositories as one example per YAML file.

## Usage

### Docker

The generator can be executed in Docker using a command like this:

```nohighlight
docker run \
    -v $PWD/path/to/output-folder:/opt/crd-docs-generator/output \
    -v $PWD:/opt/crd-docs-generator/config \
    gsoci.azurecr.io/giantswarm/crd-docs-generator:0.11.0 \
      --config /opt/crd-docs-generator/config/config.example.yaml
```

Here, the tag `0.11.0` is the version number of the crd-docs-generator release you're going to use. See our GitHub releases for available tags.

Run `crd-docs-generator version` (or `crd-docs-generator --version`) to print the version, commit and build time of a binary. Neither needs a config file.

The volume mapping defines where the generated output will land.

### Development

With Go installed and this repository cloned, you can exetute the program like this:

```nohighlight
go run main.go --config config.example.yaml
```

See the `config.example.yaml` file for an idea how to configure your source repositories.

## Reader questions for search

A CRD's `metadata` block can carry `user_questions`, a list of questions a reader might type into a search box. Site search weighs that field heavily, because it is the one place a page says what it answers in a reader's words rather than the schema's.

```yaml
    metadata:
      silences.observability.giantswarm.io:
        owner:
          - https://github.com/orgs/giantswarm/teams/team-atlas
        user_questions:
          - How do I stop an alert from paging me during maintenance?
```

Write them by hand, one set per CRD. They can't be derived from the CRD, whose descriptions are Go doc comments, and a question built from one reads like a schema field name. That is worse than no question at all: it fills the field with the page's own vocabulary, which is the thing the field exists to supplement, and the reader who searched in their own words still misses the page.

The schema checks only shape. Each question must end in a question mark and stay under 100 characters, matching the front matter checks on the docs site.

### Rendering them

Values reach a template HTML-escaped, because the generator parses with `html/template`. An apostrophe in a question becomes `&#39;` unless the template passes the value through the `raw` function:

```nohighlight
{{- with .Metadata.UserQuestions }}
user_questions:
{{- range . }}
  - {{ . | raw }}
{{- end }}
{{- end }}
```

## TODO

- Parse template only once instead of for every CRD
