### CheckBox
***
HTML Code

    <div wicket:id="{logic}Block" class="form-group col-xl-12 col-lg-12 col-md-12 col-sm-12 col-xs-12">
        <wicket:container wicket:id="{logic}IContainer">
            <label>&nbsp;</label>
            <span style="display: block">
                <label>
                    <input type="checkbox" wicket:id="{logic}Field"> Is {logic} ?
                </label>
            </span>
            <span wicket:id="{logic}Feedback" class="help-block"></span>
        </wicket:container>
    </div>
***
Java Code

    protected WebMarkupBlock {logic}Block;
    protected WebMarkupContainer {logic}IContainer;
    protected Boolean {logic}Value;
    protected CheckBox {logic}Field;
    protected TextFeedbackPanel {logic}Feedback;
	
    protected void init{Logic}Block() {
        this.{logic}Block = new WebMarkupBlock("{logic}Block");
        this.form.add(this.{logic}Block);
        this.{logic}IContainer = new WebMarkupContainer("{logic}IContainer");
        this.{logic}Block.add(this.{logic}IContainer);
        this.{logic}Field = new CheckBox("{logic}Field", new PropertyModel<>(this, "{logic}Value"));
        this.{logic}Field.setLabel(Model.of("{Logic}"));
        this.{logic}IContainer.add(this.{logic}Field);
        this.{logic}Feedback = new TextFeedbackPanel("{logic}Feedback", this.{logic}Field);
        this.{logic}IContainer.add(this.{logic}Feedback);
    }