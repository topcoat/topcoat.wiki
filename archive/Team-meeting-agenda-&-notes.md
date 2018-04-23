# Agenda
Park here the items you'd like to discuss in the next team meeting:

#11/15 team meeting notes
Components design
- adobe legal denied the contractor (missing a legal document to get vendor approved)
- back to the drawing board
- have another contractor set; could start next week, or the week after (thanksgiving)

Next steps
- need to define the scope of the project (e.g. page transitions, scrolling, animations, swiping)
- list the UI metaphors that we want (swiping, sliding, scrolling), investigate how they are best implemented on each platform 
- go through the sample apps, identify UI patterns that always come back, look at the options

Goals for the sample apps:
- ensure the usability of the toolkit, decent developer experience, clean code, etc.
- performance comparable with native apps (we need to add a couple of apps there)
- ensure we have the right UI metaphors (may need to look at more native apps)

# 11/1 team meeting notes
Topcoat (Northstart + ThinSkin):
- github - one repo to start with
 
commonality: brand is the common element (aesthetics)
- little dependencies 
- would be nice to have the same CSS pre-processor
- common style element (e.g. colors)
 
Northstar status:
- Northstar repo in adobe's github
- not based on bootstrap anymore
- update from Andrew: we have the ok to go open source with ThinSkin as Topcoat mobile - we can create the Topcoat repo on adobe
- if people ask, how do we message? 
- consistent set of components between our products
- disclaimer - no promises, under development
- should put some kind of release schedule - just say we're working on master for the moment
 
Benchmarking progress
- have a way to measure load time and function execution performance on desktop p& mobile
- works with phonegap apps as well
- mostly manual stuff - could be automated further 
 
Automating tests & report back to a server
- sounds a like like browserscope... we could use google app engine for this
- PG team owns some EC2 instances
 
Contractor starting nov 1st. to work on design for mobile platform
- next week should have two samples (two screens)
- nov 16 first set of UI element finished
- nov 30 the remaining set
- dec 7 sample of design

Plan to build the application in the same time, to exercise the design? Christophe offered to do this.
Good idea - design upfront sounds too waterfall-ish. need to build apps and design at the same time.
 
List of sample apps? We need about 5 or 6. Different form factors (phone/tablets) - navigation patterns are different, also the components.
- there are the apps that Christophe's team published, we can use those. They are all open source.
 
Northstar will migrate to the Topcoat repo
 
CSS preprocessor:
- should be node-based 
- less is not maintained. We could maintain it. 
- need to reach out to Divya
- we should try to have the same pre-processor for both (desktop & mobile)
 
Plan
- do the benchmark infrastructure
- as we do the apps, run the tests on them
- the list of components: will have the results of the survey next week. We can decide the initial list in the next meet up.
- flex team tested with high speed cameras; brackets too
 
(all our target platforms have flexboxes - we can make a better grid)
 
Brian to move the doc from google drive to git repo; create milestones there.
