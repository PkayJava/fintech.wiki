    // block initialization place
    protected void init{Name}Block(){}

    // model value for keep value from user input and for display back to webpage
    protected String {name}Value

    // model value could be list of object in the case of it is using with table
    protected List<Map<String,Object>> {name}Value

    // Block for Input Container or View Container
    // a block could have both view container and input container
    protected WebMarkupBlock {name}Block;

    // Input Container
    // Text / Email / Number / TextArea
    // Single Choice / Multiple Choice
    // Color Picker / Date Picker / Time Picker
    protected WebMarkupContainer {name}IContainer; 

    // View Container
    // readonly view
    protected WebMarkupContainer {name}VContainer;