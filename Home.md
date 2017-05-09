Welcome to the stroustrup_ppp wiki!
I am unable to understand this part what this part do.

chapter9/ex.2  stroustrup programming 

// operators
ostream& operator<<(ostream& os, const Name_pairs& np)
{
    if (np.get_name().size() != np.get_age().size())
        error("<<: name and age must be the same size");
    for (int i = 0; i<np.get_name().size(); ++i)
        os << '(' << np.get_name()[i] << ',' << np.get_age()[i] << ')' << endl;
    return os;
}

bool operator==(const Name_pairs& a, const Name_pairs& b)
{
    if (a.get_name().size()!=b.get_name().size() || a.get_age().size() != b.get_age().size())
        return false;
    bool equal = true;
    for (int i = 0; i<a.get_name().size(); ++i) {
        if (a.get_name()[i] != b.get_name()[i])
            return false;
    }
    for (int i = 0; i<a.get_age().size(); ++i) {
        if (a.get_age()[i] != b.get_age()[i])
            return false;
    }
    return true;
}

bool operator!=(const Name_pairs& a, const Name_pairs& b)
{
    return !(a==b);
}