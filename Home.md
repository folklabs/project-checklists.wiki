# ABOUT THIS WIKI
This wiki is for adding guides and notes on how we run projects and how to use this repo.
It is divided into sections which roughly map to the various phases of a project. Since we aim to work in an agile way, it cannot detail each sprint but, instead, aims to be a flight-check style list which can be used to ensure that all tasks which need to be done on a typical website project build have been addressed.

## 00 Project admin & setup

### Configure project management systems
* [ ] Set up project on GDrive
* [ ] Set up project on Dropbox
* [ ] Set up project on Trello
* [ ] Set up client and project budget on Harvest
* [ ] Set up client and project on Crunch
* [ ] Duplicate & populate Work Estimate Template
* [ ] Duplicate & populate Client Proposal Template
* [ ] Create / review client's Mission Statement
* [ ] Create / review client's business analysis & SWOT
* [ ] Create / review organisational strategy for end product

### Set up development environment
* [ ] Set up project on Pantheon / alternate dev platform
* [ ] Set up project on GitHub
* [ ] Install CSS Source Maps tech so sources of SASS code can be read in Chrome
* [ ] Document development environment

## 01 Research phase
* [ ] Perform initial content and content model audit
* [ ] Define user roles
* [ ] Define maximum of 3 personas which typify top priority user roles
* [ ] List out Epics - high level functions which need to be split down into individual user stories
* [ ] Break up Epics into User Stories
* [ ] Collect User Stories into Themes
* [ ] Identify stakeholders and project liaison at client organisation
* [ ] Record project objectives to support strategic goals
* [ ] Determine approximate project budget and timeline
* [ ] Divide User Stories into Version 1.0 backlog and Stretch goal stories
* [ ] Commit to deliver V1.0 Backlog and as many Stretch Goals as possible
* [ ] Prepare project charter to scope project and get authorisation to proceed
* [ ] Get requirements document approved signed by client
* [ ] Duplicate and populate Audience research template
* [ ] Survey existing brand guides, digital branding and identity
* [ ] Gather example competitor sites
* [ ] Survey existing web assets and content, email alerts and transactional emails
* [ ] Inventory and audit existing content (see external resources) into Content Audit template
* [ ] Duplicate & Populate Compliance Template
* [ ] Research competitors in the same field & organisations providing similar service in other markets
* [ ] Create Priority Features Matrix based on Competitor Analysis
* [ ] Define a Theory of Change & Test as many project Assumptions as possible
* [ ] Duplicate & populate Monitoring & Evaluation plan template
* [ ] Capture user stories into Github
* [ ] Check user stories cover every page and listing page on site
* [ ] Gather visual design inspiration
* [ ] Use User Stories to define User Journeys
* [ ] Use

## 02 Analysis phase
* [ ] UX: Generate minimum number of User Personae based on new or existing customers
* [ ] UX: Assign User Scenarios or Key User Goals & Tasks to relevant Personae
* [ ] UX: Flowchart User Journeys to achieve User Goals for each Personae
* [ ] Duplicate & rename User Stories template 1 comment
* [ ] Populate User Story Template with stories based on personae
* [ ] Develop Content Requirements with examples
* [ ] Create sitemap document
* [ ] Define Technical Requirements & Minimum System Requirements for your users
* [ ] Create content migration instructions
* [ ] Hold Folk Labs meeting to agree on what can actually be built
* [ ] Define content & functionality & final Project Scope 1 comment

## 03 Design phase

### Users
* [ ] Define set of personae
* [ ] Create matrix of user roles and permissions

### Information Architecture
* [ ] Define Organisation Scheme (Taxonomy Vocabularies)
* [ ] Define Content Categories (Taxonomies)
* [ ] Define Category Labels (Taxonomy Terms)
* [ ] Mockup site navigation with sitemap
* [ ] Define URL path structures, menus, vocabularies, views, node reference

### Interface and User Experience
* [ ] Duplicate & populate Wireframe Layout List Template 1
* [ ] Wireframe mobile layouts first then expand to tablet, then finally desktop
* [ ] User test paper prototypes on 1–3 subjects
* [ ] Develop Style Tiles
* [ ] Decide on media query widths
* [ ] Use Style Tiles to create Visual Comps for key responsive screen sizes
* [ ] Generate and document HTML Styleguide

### Site icons
* [ ] Design site icon(s)
* [ ] Generate all required site favicons and icons using realfavicongenerator.net <http://realfavicongenerator.net/>

### Theming
* [ ] Convert Style Guide style code into Theme


## ADMIN CONFIGURATION

### Site notifications and mails
* [ ] Rewrite all admin site notification emails to be clear and usable

### Rules

### Flags

### Admin dashboard views

### Contexts

## 04 Content development & Search engine optimisation
### SEO
* [ ] Brainstorm Keyword Research
* [ ] Categorise each specific Keyword Phrase into groups
* [ ] Use Google's keyword research tools to find related phrases
* [ ] Export keyword phrase sets which we need to promote most heavily across all the site content and navigation
* [ ] Rank and prioritise which keyword phrases are most popular and relevant to the client's business
* [ ] Remove keyword phrases with are obviously not relevant or suffer from extremely low search counts
* [ ] Determine which keyword phrases are already heavily targeted and identify areas of potentially competitive phrases
* [ ] Compare number of searches each keyword phrase gets compared with its relevance and its competitiveness level to determine which phrases should be promoted
* [ ] Install modules: google_analytics, search404, metatag, global_redirect, redirect, xmlsitemap, site_map.
* [ ] seositecheckup.com <http://seositecheckup.com/>
* [ ] Check Google Analytics is connected and tracking new code
* [ ] Configure Site map
* [ ] Authenticate with Google
* [ ] Submit XML sitemap to Google
* [ ] Authenticate with Bing
* [ ] Submit XML sitemap to Bing
* [ ] Check for broken links. [W3C Link Checker](validator.w3.org—checklink) <http://validator.w3.org/checklink)>
* [ ] Track the site with Google Analytics
### Tools
* www.amazeelabs.com—drupal-seo-checklist-2013 <http://www.amazeelabs.com/en/blog/drupal-seo-checklist-2013>

## Launch-specific content
* [ ] Draft and publish a Press release and site page about new site launch
* [ ] Draft then queue-up Facebook and Twitter posts promoting the new launch

## Dev-Ops
* [ ] Review https://docs.acquia.com/articles/pre-launch-check-list

### Content
* [ ] Set all completed content to Published

### Domain
* [ ] Switch domain across
* [ ] Set URL redirections in .htaccess

### Server
* [ ] Mothball old site

### Email
* [ ] Check correct recipient email is set in admin/structure/contact
* [ ] Enable social sharing widgets
* [ ] Integrate Twitter account into site

### After going live
* [ ] On Pantheon, check dev and test sites are password protected
* [ ] Check no live cached content refers back to dev/test

### Security
* [ ] Update Mollom keys

## Ongoing monitoring
Monitor site for first few days to ensure it isn't overwhelmed with returning users

## Documentation

## Support

***

## GITHUB LABELS

### Category
* spike / research-needed
* epic
* story
* theme
* task
* question
* feature-request
* help-needed

### Phase
* interface / ux
* content / seo
* site-build
* testing
* migration
* launch / dev-ops
* documentation

### Components/Features (epics)
* f-admin
* f-events
* f-forums
* f-notifications
* f-user profiles
* f-documentation

### As... user role (permissions not personae)
* as-unauthenticated
* as-authenticated
* as-editor
* as-admin

### Priority
* p1-bug
* p2-high
* p3-low