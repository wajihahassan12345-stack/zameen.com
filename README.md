import gradio as gr

def predict_rent(area_marla, bedrooms, baths, property_type, location):
    if area_marla is None or bedrooms is None or baths is None:
        return "No prediction", "Please fill in every field."
    if area_marla <= 0:
        return "No prediction", "Area must be greater than 0 Marla."
    if bedrooms < 1 or baths < 1 or bedrooms != int(bedrooms) or baths != int(baths):
        return "No prediction", "Bedrooms and baths must be whole numbers, at least 1."

    rent_value = predict_rent_value(loaded, area_marla, bedrooms, baths, property_type, location)

    notes = []
    inputs = {"area_marla": area_marla, "bedrooms": bedrooms, "baths": baths}
    for name, value in inputs.items():
        low, high = loaded["ranges"][name]
        if value < low or value > high:
            notes.append("WARNING: %s = %s is outside the training range (%.1f to %.1f). "
                         "The result is an extrapolation and may be unreliable."
                         % (name, value, low, high))

    if rent_value < 0:
        rent_value = 0.0
        notes.append("The model predicted a negative rent, so it was set to 0.")

    rmse_text = format(round(loaded["test_rmse"]), ",")
    notes.append("The model's typical error on test data (RMSE) is Rs %s. This is large "
                 "compared with small rents, so treat the estimate as a rough guide only."
                 % rmse_text)

    if len(notes) == 1:
        notes.insert(0, "All inputs are within the training range.")

    message = "Rs %s per month (rough estimate)" % format(round(rent_value), ",")
    return message, "\n".join(notes)

app = gr.Interface(
    fn=predict_rent,
    inputs=[
        gr.Number(label="Area (Marla)", value=10),
        gr.Number(label="Bedrooms", value=3, precision=0),
        gr.Number(label="Bathrooms", value=3, precision=0),
        gr.Dropdown(choices=loaded["types"], value="House", label="Property type"),
        gr.Dropdown(choices=loaded["locations"], value="Other", label="Location"),
    ],
    outputs=[gr.Textbox(label="Estimated monthly rent"), gr.Textbox(label="Notes")],
    title="Islamabad / Rawalpindi Rent Predictor",
    description="Multiple linear regression on Zameen.com rental listings (2018-19).",
    flagging_mode="never",
)

app.launch(share=True)
