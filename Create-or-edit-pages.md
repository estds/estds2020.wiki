

All pages should contain a header section where the basic parameters are declared. A header section looks like this:

~~~
---
layout: page
title: "Invited Speakers"
lang: en
ref: invited-page
---
~~~

The above header section contains four fields:
* ``layout``: the layout of the page, which should be set to ``default``, ``page`` or ``event`` (see below for different uses).
* ``title``: the title of the page, which is recommended to be within quotation marks.
* ``lang``: the language of the page, which should be either ``en`` (English) or ``zh`` (Chinese).
* ``ref``: a unique ID of the page, which should not contain any blank space in it. Pages and their translation pages should share the same ID.

## Layout

The three layout plans, ``default``, ``page`` and ``event``, are inter-related. The ``event`` layout is based on the ``page``, while the ``page`` layout is based on the ``default``.

### The ``default`` layout

The ``default`` layout features the universal header navigation bar and the footer, while the content parts takes the full width of the screen. An example could be ``/greener/index.html``. To use this layout, knowledge of HTML and CSS is recommended.

### The ``page`` layout

The ``page`` layout is the recommended layout for all pages. You can use either HTML or Markdown syntax to write pages in this layout. It features content section on the left of the screen with a breadcrumb bar, and a sidebar on the right. An example could be ``/about/index.html`` or ``/invited/index.md``.

### The ``event`` layout

The ``event`` layout is designed for events in the programmes of the Forum. Besides the above fields in the header section above, additional fields could be included.

Information from all pages in the ``event`` layout will be automatically included in the [[calendar subscription feed]].

~~~
---
layout: event
title: Hydrology
ref: session-hydrology
lang: en
parent: programmes-page
start: 2020-10-19 14:00
end: 2020-10-19 16:00
place: "Room X"
---
~~~

The additional fields, ``start``, ``end`` and ``place`` each contains information for the starting time, ending time and place of the event. Value of the ``start`` or ``end`` field should be in the format of ``yyyy-mm-dd hh:mm``, for example, ``2020-10-19 14:00``.

The ``parent`` field defines the parent page of the current page. Please see [**Sub pages**](#sub-pages) section on this page for for details.

## Syntax



### HTML

### Markdown

## Sub pages