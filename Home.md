**ABOUT THIS WIKI:** This wiki is for adding guides and notes on how we run projects and how to use this repo. It is divided into sections which roughly map to the various phases of a project. Since we aim to work in an agile way, it cannot detail each sprint but, instead, aims to be a flight-check style list which can be used to ensure that all tasks which need to be done on a typical website project build have been addressed.

***

## 00 Project admin & setup

### Configure project management systems
1. [ ] Set up project on GDrive
1. [ ] Set up project on Dropbox
1. [ ] Set up project on Trello
1. [ ] Set up client and project budget on Harvest
1. [ ] Set up client and project on Crunch
1. [ ] Duplicate & populate Work Estimate Template
1. [ ] Duplicate & populate Client Proposal Template
1. [ ] Create / review client's Mission Statement
1. [ ] Create / review client's business analysis & SWOT
1. [ ] Create / review organisational strategy for end product

### Set up development environment
1. [ ] Set up project on Pantheon / alternate dev platform
1. [ ] Set up project on GitHub
1. [ ] Install CSS Source Maps tech so sources of SASS code can be read in Chrome
1. [ ] Document development environment

## 01 Research phase
1. [ ] Perform initial content and content model audit
1. [ ] Define user roles (don't neglect admin and editor roles!)
1. [ ] Define maximum of 3 personas typical of priority user roles
1. [ ] List out Epics (high level functions)
1. [ ] Break up Epics into User Stories
1. [ ] Collect User Stories into Themes
1. [ ] Prioritise stories on axes (x= ease of development and y = "value to users")
1. [ ] Identify stakeholders and project liaison at client organisation
1. [ ] Record project objectives to support strategic goals
1. [ ] Determine approximate project budget and timeline
1. [ ] Divide User Stories into Version 1.0 backlog and Stretch goal stories
1. [ ] Commit to deliver V1.0 Backlog and as many Stretch Goals as possible
1. [ ] Prepare project charter to scope project and get authorisation to proceed
1. [ ] Get requirements document approved signed by client
1. [ ] Duplicate and populate Audience research template
1. [ ] Survey existing brand guides, digital branding and identity
1. [ ] Gather example competitor sites
1. [ ] Survey existing web assets and content, email alerts and transactional emails
1. [ ] Inventory and audit existing content (see external resources) into Content Audit template
1. [ ] Duplicate & Populate Compliance Template
1. [ ] Research competitors in the same field & organisations providing similar service in other markets
1. [ ] Create Priority Features Matrix based on Competitor Analysis
1. [ ] Define a Theory of Change & Test as many project Assumptions as possible
1. [ ] Duplicate & populate Monitoring & Evaluation plan template
1. [ ] Capture user stories into Github
1. [ ] Check user stories cover every page and listing page on site
1. [ ] Gather visual design inspiration
1. [ ] Use User Stories to define User Journeys
1. [ ] Use

## 02 Analysis phase
1. [ ] UX: Generate minimum number of User Personae based on new or existing customers
1. [ ] UX: Assign User Scenarios or Key User Goals & Tasks to relevant Personae
1. [ ] UX: Flowchart User Journeys to achieve User Goals for each Personae
1. [ ] Duplicate & rename User Stories template 1 comment
1. [ ] Populate User Story Template with stories based on personae
1. [ ] Develop Content Requirements with examples
1. [ ] Create sitemap document
1. [ ] Define Technical Requirements & Minimum System Requirements for your users
1. [ ] Create content migration instructions
1. [ ] Hold Folk Labs meeting to agree on what can actually be built
1. [ ] Define content & functionality & final Project Scope 1 comment

## 03 Design phase

### Users
1. [ ] Define set of personae
1. [ ] Create matrix of user roles and permissions

### Information Architecture
1. [ ] Define Organisation Scheme (Taxonomy Vocabularies)
1. [ ] Define Content Categories (Taxonomies)
1. [ ] Define Category Labels (Taxonomy Terms)
1. [ ] Mockup site navigation with sitemap
1. [ ] Define URL path structures, menus, vocabularies, views, node reference

### Interface and User Experience
1. [ ] Duplicate & populate Wireframe Layout List Template 1
1. [ ] Wireframe mobile layouts first then expand to tablet, then finally desktop
1. [ ] User test paper prototypes on 1–3 subjects
1. [ ] Develop Style Tiles
1. [ ] Decide on media query widths
1. [ ] Use Style Tiles to create Visual Comps for key responsive screen sizes
1. [ ] Generate and document HTML Styleguide

### Site icons
1. [ ] Design site icon(s)
1. [ ] Generate all required site favicons and icons using realfavicongenerator.net <http://realfavicongenerator.net/>

### Theming
1. [ ] Convert Style Guide style code into Theme


## ADMIN CONFIGURATION

### Site notifications and mails
1. [ ] Rewrite all admin site notification emails to be clear and usable

### Rules

### Flags

### Admin dashboard views

### Contexts

## 04 Content development & Search engine optimisation
### SEO
1. [ ] Brainstorm Keyword Research
1. [ ] Categorise each specific Keyword Phrase into groups
1. [ ] Use Google's keyword research tools to find related phrases
1. [ ] Export keyword phrase sets which we need to promote most heavily across all the site content and navigation
1. [ ] Rank and prioritise which keyword phrases are most popular and relevant to the client's business
1. [ ] Remove keyword phrases with are obviously not relevant or suffer from extremely low search counts
1. [ ] Determine which keyword phrases are already heavily targeted and identify areas of potentially competitive phrases
1. [ ] Compare number of searches each keyword phrase gets compared with its relevance and its competitiveness level to determine which phrases should be promoted
1. [ ] Install modules: google_analytics, search404, metatag, global_redirect, redirect, xmlsitemap, site_map.
1. [ ] seositecheckup.com <http://seositecheckup.com/>
1. [ ] Check Google Analytics is connected and tracking new code
1. [ ] Configure Site map
1. [ ] Authenticate with Google
1. [ ] Submit XML sitemap to Google
1. [ ] Authenticate with Bing
1. [ ] Submit XML sitemap to Bing
1. [ ] Check for broken links. [W3C Link Checker](validator.w3.org—checklink) <http://validator.w3.org/checklink)>
1. [ ] Track the site with Google Analytics
### Tools
* www.amazeelabs.com—drupal-seo-checklist-2013 <http://www.amazeelabs.com/en/blog/drupal-seo-checklist-2013>

## Launch-specific content
1. [ ] Draft and publish a Press release and site page about new site launch
1. [ ] Draft then queue-up Facebook and Twitter posts promoting the new launch

## Dev-Ops
1. [ ] Review https://docs.acquia.com/articles/pre-launch-check-list

### Content
1. [ ] Set all completed content to Published

### Domain
1. [ ] Switch domain across
1. [ ] Set URL redirections in .htaccess

### Server
1. [ ] Mothball old site

### Email
1. [ ] Check correct recipient email is set in admin/structure/contact
1. [ ] Enable social sharing widgets
1. [ ] Integrate Twitter account into site

### After going live
1. [ ] On Pantheon, check dev and test sites are password protected
1. [ ] Check no live cached content refers back to dev/test

### Security
1. [ ] Update Mollom keys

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
