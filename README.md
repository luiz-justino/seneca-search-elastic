![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# seneca-search-elastic

[![npm version](https://img.shields.io/npm/v/seneca-search-elastic.svg)](https://npmjs.com/package/seneca-search-elastic)
[![build](https://github.com/senecajs/seneca-search-elastic/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-search-elastic/actions/workflows/build.yml)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-search-elastic/badge.svg)](https://snyk.io/test/github/senecajs/seneca-search-elastic)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

## Install

```sh
npm install seneca-search-elastic
```

## Quick Example

```js
require('seneca')()
  .use('seneca-search-elastic')
```

## More Examples

See [test/](test/) for more usage examples.

## Motivation

Elasticsearch plugin for Seneca search.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-search-elastic/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

See [source](https://github.com/senecajs/seneca-search-elastic) for API details.

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

### Running tests

```sh
npm run test
```

## Background

Uses [Elasticsearch](https://www.elastic.co/) as the search backend.
