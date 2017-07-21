The biggest problems I ran into revolved around deciding how to implement the add and
edit forms. I began by using a single component for add, and another component for edit
with logic to determine which list was being modified. The logic posed big problems, and
the fact that I wasn't leave the route, I had to deal with hiding and showing the form and
Datatable. Additionally, I had to deal with rerendering the Datatable or manually adding,
removing, or editing rows.

Outside of the development process itself, coming to terms with the fact that I did not
have time to implement a third-party API, was something that I found tough to let go of.

I had trouble implementing the Datatable select extension, the Datatable editor plugin, implementing
select inputs, and even installing a bootstrap carousel. While there were third-party solution
available via NPM and bower, I chose to find my own solution, and often found some sort
of workaround if I felt I was wasting time on a feature that didn't help me produce
the minimum viable product.