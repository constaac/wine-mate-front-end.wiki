I began this project by identifying some sort of real-life need that could be
solved with a web-application. My father collects wine, so I realized I could build
an application that allows him to keep tabs on his collection, and access it while
away from home.

Originally, I had planned to utilize a third-party API to provide search functionality
rather than entering information about a bottle by hand. The objects that are returned
from these API's are generally very elaborate, and handling all of that information
while building my first application in Ember seemed like a bit of a stretch for my
deadline, which was 4 days away.

I began by coming up with some user stories, some of which had to be scrapped (having
to do with 3rd Party API functionality). From that point, I began sketching out
wireframes to envision the layout of the UI. The entire process was tricky with
trying to balance envisioning features whilst learning a new framework.

I had worked with Datatables during my last project and felt fairly confident that
I could implement them. I found Addepar Ember Tables via a Google search, but realized
that implementing them would come with a learning curve that I did not have time to
account for. Thus, I chose to find a way to implement traditional Datatables.

I had previously used the Datatables Editor plugin, which hid a lot of its functionality
behind the scenes, and required a very specific format to persist data to an API. While
the implementation of the editor is very robust, the setup did not seem like a good idea
to interwine with Ember and its already opinionated data store system.

I implemented the Datatable itself by creating one component that used an if statement
to decide if the quantity row should be displayed (the only difference between the
2 lists).

Once authentication was implemented and could communicate with my API (which was set
up prior to front-end development), I worked on Implementing the datatables. The tables
were populated via a GET request via the datastore, and was able to display data that
I had populated via curl scripts.

I decided to implement add and edit buttons within each entry's row so that targeting
the entry itself would be rather seamless. I began with the delete functionality, since
it didn't rely on developing a form field. When the delete button is fired, the record is
deleted, and assuming it is successful, the row is deleted from the datatable via a
datatables API function.

The add and edit functionalities were solved by creating routes for each list and then for
each function. By moving to a new route, I could garuntee that the datatable itself would
rerender to reflect the changed made to the backend API.

The add form is a blank form that has default values set, if the user does not enter
a value. The editor form is an extremly similar form, but is populated with the data
from the entry that is being edited.