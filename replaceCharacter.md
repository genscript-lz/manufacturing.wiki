private String replaceCharacter(String str) {
        if (str == null) {
            return "";
        }
        Matcher m = Pattern.compile("<a\\s?[^>]+>", Pattern.CASE_INSENSITIVE).matcher(str);
        if (m.find()) {
            str = m.replaceAll("<a>");
        }
        StringBuffer unicodeStr = new StringBuffer("");
        for (int i = 0; i < str.length(); i++) {
            char uni = str.charAt(i);
            unicodeStr.append("&#").append((int) uni).append(";");
        }
        String result = unicodeStr.toString();
        result = result.replaceAll("&#60;&#98;&#114;&#62;", "<br>");
        result = result.replaceAll("&#60;&#98;&#114;&#47;&#62;", "<br/>");
        result = result.replaceAll("&#60;&#105;&#62;", "<i>");
        result = result.replaceAll("&#60;&#47;&#105;&#62;", "</i>");
        result = result.replaceAll("&#60;&#98;&#62;", "<b>");
        result = result.replaceAll("&#60;&#47;&#98;&#62;", "</b>");
        result = result.replaceAll("&#60;&#115;&#117;&#98;&#62;", "<sub>");
        result = result.replaceAll("&#60;&#47;&#115;&#117;&#98;&#62;", "</sub>");
        result = result.replaceAll("&#60;&#115;&#117;&#112;&#62;", "<sup>");
        result = result.replaceAll("&#60;&#47;&#115;&#117;&#112;&#62;", "</sup>");
        result = result.replaceAll("&#60;&#117;&#108;&#62;", "<ul>");
        result = result.replaceAll("&#60;&#47;&#117;&#108;&#62;", "</ul>");
        result = result.replaceAll("&#60;&#108;&#105;&#62;", "<li>");
        result = result.replaceAll("&#60;&#47;&#108;&#105;&#62;", "</li>");
        result = result.replaceAll("&#60;&#104;&#53;&#62;", "<h5>");
        result = result.replaceAll("&#60;&#47;&#104;&#53;&#62;", "</h5>");
        result = result.replaceAll("&#60;&#47;&#97;&#62;", "</a>");
        result = result.replaceAll("&#60;&#97;&#62;", "<a>");
        result = result.replaceAll("&#38;&#35;&#57;&#52;&#53;&#59;", "&#945;");
        result = result.replaceAll("&#38;&#35;&#57;&#52;&#54;&#59;", "&#946;");
        result = result.replaceAll("&#38;&#35;&#57;&#52;&#55;&#59;", "&#947;");
        result = result.replaceAll("&#38;&#35;&#57;&#52;&#56;&#59;", "&#948;");
        result = result.replaceAll("&#38;&#35;&#57;&#52;&#57;&#59;", "&#949;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#48;&#59;", "&#950;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#49;&#59;", "&#951;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#50;&#59;", "&#952;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#51;&#59;", "&#953;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#52;&#59;", "&#954;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#53;&#59;", "&#955;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#54;&#59;", "&#956;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#55;&#59;", "&#957;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#56;&#59;", "&#958;");
        result = result.replaceAll("&#38;&#35;&#57;&#53;&#57;&#59;", "&#959;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#48;&#59;", "&#960;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#49;&#59;", "&#961;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#50;&#59;", "&#962;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#51;&#59;", "&#963;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#52;&#59;", "&#964;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#53;&#59;", "&#965;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#54;&#59;", "&#966;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#55;&#59;", "&#967;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#56;&#59;", "&#968;");
        result = result.replaceAll("&#38;&#35;&#57;&#54;&#57;&#59;", "&#969;");
        return result;
    }