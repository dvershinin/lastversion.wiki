## tl;dr

* Use `lastversion --format json REPO | jq .spec_tag` in addition to version obtained from `lastversion REPO` to keep your `.spec` files clean and human editable.
* Generate your `.spec` from a template 

## Why

You want to build a system that automatically builds new RPM packages, against a given GitHub repository.
Simply declaring `Version: ` obtained from `lastversion` and checking if it's newer than previously built is not sufficient. You need to also consider that `Source0` URL structure becomes different if the upstream decides to tag a new release in any unusual way. This happens more often than you can't imagine!

### Example 

Say, you had in your spec, to make it clean and pretty:

```
Version: 1.13.35.2
Source0: https://github.com/apache/incubator-pagespeed-ngx/archive/v%{version}-stable.tar.gz#/incubator-pagespeed-ngx-%{version}-stable
...
%prep
%autosetup 
```

Next time, they release a new version but this time with `v1.14.0.0` tag (no `stable`) and the clean spec has to be:

```
Version: 1.14.0.0
Source0: https://github.com/apache/incubator-pagespeed-ngx/archive/v%{version}.tar.gz#/incubator-pagespeed-ngx-%{version}
```

See how `Source0` had to be different?

So you if you want to keep your spec files clean with `Version: ` parametrized and having it reliable, you need to pass both tag and version to "something" that generates your spec file, or replace both.

Basically, you have to always have the release tag included in your `SourceX` tag URL somehow just because GitHub source URLs have to include the tag always.

How I solve it have a jinja template for spec, and then have:

```
%global upstream_version {{ version }} 
%global upstream_name incubator-pagespeed-ngx
URL: https://github.com/apache/incubator-pagespeed-ngx
Source0: %{url}/archive/{{ spec_tag }}/%{upstream_name}-{{ spec_tag }}.tar.gz
....
%autosetup -n %{upstream_name}-{{ spec_tag_no_v }}
```

Where `spec_tag` is what I get from running `lastversion --format json REPO | jq -r .spec_tag` and `spec_tag_no_v `is just the same with leading `v` stripped (because of how GitHub packages are).

    lastversion --format json  apache/incubator-pagespeed-ngx | jq -r .spec_tag

In that case, `lastversion` says it's `v%{upstream_version}-stable`.

So the generated spec file is "human-friendly":

```
%global upstream_version 1.13.35.2
%global upstream_name incubator-pagespeed-ngx
URL: https://github.com/apache/incubator-pagespeed-ngx
Source0: %{url}/archive/v%{upstream_version}-stable/%{upstream_name}-v%{upstream_version}-stable.tar.gz
....
%autosetup -n %{upstream_name}-%{upstream_version}-stable
```

The `v%{version}` maybe would make more sense for most users maybe, but I am building modules for NGINX, so I mostly have things like:

    Version: %{main_version}.%{upstream_version}

So the `spec_tag` returned by `lastversion` is the key point to the reliability, considering the human inconsistency when they file releases... I haven't documented it elsewhere because not sure if there is a better way to return the tag info for consuming in spec files.