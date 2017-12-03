### Text
***
HTML Code

    <div wicket:id="{logic}Block" class="form-group">
        <wicket:container wicket:id="{logic}IContainer">
            <label wicket:for="{logic}Field">
                <wicket:message key="{logic}Field">{{logic}Field}</wicket:message>
            </label>
            <input wicket:id="{logic}Field" type="text" class="form-control" />
            <span wicket:id="{logic}Feedback" class="help-block"></span>
        </wicket:container>
    </div>
***
Java Code (Normal Input Text)

    protected WebMarkupBlock {logic}Block;
    protected WebMarkupContainer {logic}IContainer;
    protected String {logic}Value;
    protected {SmartTextProvider} {logic}Provider;
    protected SmartTextField {logic}Field;
    protected TextFeedbackPanel {logic}Feedback;
	
    protected void init{Logic}Block() {
        this.{logic}Block = new WebMarkupBlock("{logic}Block", Size.Twelve);
        this.form.add(this.{logic}Block);
        this.{logic}IContainer = new WebMarkupContainer("{logic}IContainer");
        this.{logic}Block.add(this.{logic}IContainer);
        this.{logic}Provider = new {SmartTextProvider}();
        this.{logic}Field = new SmartTextField("{logic}Field", new PropertyModel<>(this, "{logic}Value"), this.{logic}Provider);
        this.{logic}IContainer.add(this.{logic}Field);
        this.{logic}Feedback = new TextFeedbackPanel("{logic}Feedback", this.{logic}Field);
        this.{logic}IContainer.add(this.{logic}Feedback);
    }