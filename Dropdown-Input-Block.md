### Single Choice / Multiple Choices
***
HTML Code

    <div wicket:id="{logic}Block" class="form-group col-xl-12 col-lg-12 col-md-12 col-sm-12 col-xs-12">
        <wicket:container wicket:id="{logic}IContainer">
            <label wicket:for="{logic}Field">{logic}</label>
            <select wicket:id="{logic}Field" class="form-control select2" style="width: 100%;"></select>
            <span wicket:id="{logic}Feedback" class="help-block"></span>
        </wicket:container>
    </div>
***
Java Code (Single Choice)

    protected WebMarkupBlock {logic}Block;
    protected WebMarkupContainer {logic}IContainer;
	protected {SingleProviderClass} {logic}Provider;
    protected Option {logic}Value;
    protected Select2SingleChoice<Option> {logic}Field;
    protected TextFeedbackPanel {logic}Feedback;
	
    protected void init{Logic}Block() {
        this.{logic}Provider = new {SingleProviderClass}();
        this.{logic}Block = new WebMarkupBlock("{logic}Block");
        this.form.add(this.{logic}Block);
        this.{logic}IContainer = new WebMarkupContainer("{logic}IContainer");
        this.{logic}Block.add(this.{logic}IContainer);
        this.{logic}Field = new Select2SingleChoice<>("{logic}Field", new PropertyModel<>(this, "{logic}Value"), this.{logic}Provider);
        this.{logic}Field.setLabel(Model.of("{Logic}"));
        this.{logic}IContainer.add(this.{logic}Field);
        this.{logic}Feedback = new TextFeedbackPanel("{logic}Feedback", this.{logic}Field);
        this.{logic}IContainer.add(this.{logic}Feedback);
    }
***
Java Code (Multiple Choices)

    protected WebMarkupBlock {logic}Block;
    protected WebMarkupContainer {logic}IContainer;
	protected {MultipleProviderClass} {logic}Provider;
    protected List<Option> {logic}Value;
    protected Select2MultipleChoice<Option> {logic}Field;
    protected TextFeedbackPanel {logic}Feedback;
	
    protected void init{Logic}Block() {
        this.{logic}Provider = new {MultipleProviderClass}();
        this.{logic}Block = new WebMarkupBlock("{logic}Block");
        this.form.add(this.{logic}Block);
        this.{logic}IContainer = new WebMarkupContainer("{logic}IContainer");
        this.{logic}Block.add(this.{logic}IContainer);
        this.{logic}Field = new Select2MultipleChoice<>("{logic}Field", new PropertyModel<>(this, "{logic}Value"), this.{logic}Provider);
        this.{logic}Field.setLabel(Model.of("{Logic}"));
        this.{logic}IContainer.add(this.{logic}Field);
        this.{logic}Feedback = new TextFeedbackPanel("{logic}Feedback", this.{logic}Field);
        this.{logic}IContainer.add(this.{logic}Feedback);
    }